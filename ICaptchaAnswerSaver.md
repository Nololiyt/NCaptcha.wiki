[`ICaptchaAnswerSaver<TAnswer>`](./ICaptchaAnswerSaver) can save and get captcha answer.

It will mostly be used in a [`ICaptchaFactory<TCaptchaDisplay, TAnswer>`](./ICaptchaFactory-and-ICaptcha), but the `TAnswer`s of the two types don't necessarily the same, for example, a [`ICaptchaFactory<TCaptchaDisplay, Point>`](./ICaptchaFactory-and-ICaptcha) may just use [`ICaptchaAnswerSaver<KeyValuePair<int,int>>`](./ICaptchaAnswerSaver).

