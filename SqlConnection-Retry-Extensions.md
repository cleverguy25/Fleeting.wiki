    public static Task OpenAsyncWithRetry(this SqlConnection connection)
    public static Task OpenAsyncWithRetry(this SqlConnection connection, IRetryPolicy retryPolicy)
    public static Task OpenAsyncWithRetry(this SqlConnection connection, CancellationToken cancellationToken)
    public static Task OpenAsyncWithRetry(this SqlConnection connection, CancellationToken cancellationToken, IRetryPolicy retryPolicy)