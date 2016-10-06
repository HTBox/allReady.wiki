# Development Decisions

[Mediatr Handler/Message Naming](https://github.com/HTBox/allReady/issues/1262) - Agreed that we will not apply an "Async" suffix on class/method names for Mediatr handlers, commands or queries.

[Use of ConfigureAwait](https://github.com/HTBox/allReady/issues/1313) - Agreed that we do not need to call ConfigureAwait(false) on Tasks since ASP.NET Core does not have a sync context.