[`ITicketFactory`](./ITicketFactory) can generate tickets and verify tickets.

Although it's called as ‘factory’ because it can generate something, it is more similar to [`ICaptchaAnswerSaver<TAnswer>`](./ICaptchaAnswerSaver) instead of [`ICaptchaFactory<TCaptchaDisplay, TAnswer>`](./ICaptchaFactory-and-ICaptcha) since the tickets should be directly saved by the [`ITicketFactory`](./ITicketFactory).

`GenerateNewAsync(CancellationToken)` will mostly be invoked by a [`ICaptchaFactory<TCaptchaDisplay, TAnswer>`](./ICaptchaFactory-and-ICaptcha), while `VerifyAsync(string, CancellationToken)` will mostly be invoked by a captcha-required action.

We recommend that `VerifyAsync(string, CancellationToken)` should always make the ticket invalid.