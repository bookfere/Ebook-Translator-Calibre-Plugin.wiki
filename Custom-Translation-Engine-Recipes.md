## LibreTranslate

```json
{
    "name": "LibreTranslate",
    "languages": {
        "source": {
            "English": "en"
        },
        "target": {
            "Chinese": "zh-CN"
        }
    },
    "request": {
        "url": "https://libretranslate.com/translate",
        "method": "POST",
        "headers": {
            "Content-Type": "application/json"
        },
        "data": {
            "source": "<source>",
            "target": "<target>",
            "q": "<text>"
        }
    },
    "response": "response['translatedText']"
}
```

## 彩云小译

```json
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

```json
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