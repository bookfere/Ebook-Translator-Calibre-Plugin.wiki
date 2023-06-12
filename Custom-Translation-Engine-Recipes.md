## 彩云小译

```
{
    "name": "彩云小译",
    "languages": {
        "手动指定": "custom"
    },
    "request": {
        "url": "https://api.interpreter.caiyunai.com/v1/translator",
        "method": "POST",
        "headers": {
            "content-type": "application/json",
            "x-authorization": "token 3975l6lr5pcbvidl6jl2"
        },
        "data": {
            "detect": true,
            "trans_type": "auto2zh",
            "source": "<text>"
        }
    },
    "response": "response['target']"
}
```

## 有道翻译

```
{
    "name": "有道翻译",
    "languages": {
        "手动指定": "custom"
    },
    "request": {
        "url": "https://fanyi.youdao.com/translate",
        "method": "GET",
        "data": {
            "doctype": "json",
            "i": "<text>"
        }
    },
    "response": "''.join(i['tgt'] for i in response['translateResult'][0])"
}
```