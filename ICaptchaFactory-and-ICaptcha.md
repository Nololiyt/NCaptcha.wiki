[`ICaptchaFactory<TCaptchaDisplay, TAnswer>`](./ICaptchaFactory-and-ICaptcha) could produce captcha.

For clients, it is used in this way:
1. Invoke `GenerateNewAsync(CancellationToken)` to get a instance of `ICaptcha<TCaptchaDisplay>`, which has two properties called `Id` and `Display`.
2. Record the `Id` and show the `Display` to the human user in a specific way.
3. Get the answer of the human user.
4. Invoke `VerifyAndGetTicketAsync(string, TAnswer, CancellationToken)`, send the recorded id and the human's answer to verify it, then a `string` ticket will be received (or, if the user entered it wrongly, the client may retry the process above).
5. Use the ticket to access other actions.

So, the implementions shouldP:
* Generate the captcha and save its answer with its id in `GenerateNewAsync(CancellationToken)`. To make it flexible, the saving process should be delegated to a [`ICaptchaAnswerSaver<TAnswer>`](./ICaptchaAnswerSaver).
* Verify the captcha and produce a ticket in `VerifyAndGetTicketAsync(string, TAnswer, CancellationToken)`. To make it flexible, the ticket producing and saving process should be delegated to a [`ITicketFactory`](./ITicketFactory).