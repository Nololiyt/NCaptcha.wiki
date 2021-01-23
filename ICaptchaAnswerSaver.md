[`ICaptchaAnswerSaver<TAnswer>`](./ICaptchaAnswerSaver) can save and get captcha answer.

It will mostly be used in a [`ICaptchaFactory<TCaptchaDisplay, TAnswer>`](./ICaptchaFactory-and-ICaptcha), but the `TAnswer`s of the two types don't necessarily the same. For example, a [`ICaptchaFactory<TCaptchaDisplay, Point>`](./ICaptchaFactory-and-ICaptcha) may just use an existed third-party [`ICaptchaAnswerSaver<KeyValuePair<int,int>>`](./ICaptchaAnswerSaver).

`TAnswer` is recommended to be a reference type or a nullable value type, so that `TryGetAsync(string, CancellationToken)` can return `null` to represent that there isn't such an answer or the answer has expired.

We recommend `TryGetAsync(string, CancellationToken)` to make the answer invalid in the meantime.