Futures are "proxies for a result that is initially unknown, usually
because computation of it value is yet incomplete" -- Wikipedia
(https://en.wikipedia.org/wiki/Futures_and_promises 2016/02/08). In
effect, Futures are a concurrency mechanism which abstract away the
messiness of synchronization and allow the surrounding code to be
ignorant of plumbing required to achieve concurrency.

An illustration, given the following:

```ruby
numbers = (1..100).map { |n| sleep 1; n }
#=> [1,2,3,...,100] #in about 100 seconds
```

Will return an array of the numbers 1-100 in 100 seconds. The range of
1..100 is processed in series; 1 is processed, THEN 2 is processed,
etc. As such, the latency introduced by the sleep call is
additive. Effectively the runtime growth rate of this scenario is
O(n); the runtime of processing a range is directly proportional to
the size of the range. If there were a way to process the elements in
the range 1..100 concurrently, the affects of the sleep call could be
mitigated; process 1 AND 2, etc -- while 1 sleeps, 2 is also
sleeping. In this case, the array of elements in the range 1..100 is
returned in about 1 second. The runtime growth rate has been cut to
O(1); adding or removing elements from the range will have negligible
affect to the total runtime.

```ruby
futures = (1..100).map { |n| Futurist::Future.new { sleep 1; n } }
numbers = futures.map(&:value)
#=> [1,2,3,...,100] #in about 1 second
```

What's more, is the synchronization logic is abstracted away in the
call to Futurist::Future#value. The cross-cutting concern of
concurrency is isolated from the main bit of logic.

## A practical example

A practical example, imagine an operation which fetches remote data
for a list of users:

```ruby
users_data = users.map { |user|
  Net::HTTP.get(URI("http://remote-data-provider.example/users/#{user.id}"))
}
```

In the above example, users are processed in series, only one element
of the users collection is processed at a time. The latency costs
waiting for the HTTP call to complete are additive; giving us run-time
approximating O(n). Futures allow us to process the list of users
concurrently which reduces the run-time to something approaching O(1).

```ruby
users_data = users.map { |user|
  Futurist::Future.new { Net::HTTP.get(URI("http://remote-data-provider.example/users/#{user.id}")) }
}.
map(&:value)
```