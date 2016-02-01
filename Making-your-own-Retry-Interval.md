Retry interval is just a `Func<int, TimeSpan>`.  The int is the current retry count and the return is a timespan.

So fixed interval just returns the same interval every time, linear returns the interval * the retry count, and exponentional return 2^(the retry count)*interval.

So whatever other logic you can think of is possible by passing a custom function to the RetryPolicy.