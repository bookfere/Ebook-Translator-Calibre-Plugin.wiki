__English__ · [简体中文](https://github.com/bookfere/Ebook-Translator-Calibre-Plugin/wiki/简体中文)

---

## Features

* Support both "Advanced Mode" and "Batch Mode" for different usage situations.
* Support languages supported by the selected translation engine (e.g. Google Translate supports 134 languages)
* Support multiple translation engines, including Google Translate, ChatGPT, Gemini Pro, Claude, DeepL and so on
* Support custom translation engine (you can configure to parse the response in JSON or XML format)
* Support all ebook formats supported by Calibre (48 input formats, 20 output formats), as well as additional formats such as .srt and .pgn
* Support to translate more than one ebooks (Batch Mode). The translation process of each book is carried out simultaneously without affecting one another 
* Support to review and edit translation result before outputting to ebook file (Advanced Mode)
* Support caching translated content, with no need to re-translate after request failure or network interruption
* Provide a large number of customization settings, such as saving translated ebooks to Calibre library or designated location

---

## A Brief Tour

* ▶️ [How to Translate Ebook into a Specified Language by Ebook Translator (A Calibre Plugin)](https://www.youtube.com/watch?v=mNEL0UEMOeU)
* ▶️ [Como traduzir ebooks Kindle 2024](https://www.youtube.com/watch?v=ragP7kbPGRc)

## Community Tutorial

* ▶️ [Translate Ebooks in SECONDS! This Automatic Translator is a GAME CHANGER!](https://www.youtube.com/watch?v=kV_j-Up85Ww)
* ▶️ [Aprenda a Traduzir Ebooks com Plugin do Calibre | Mantendo Layout Original](https://www.youtube.com/watch?v=tQWIOA75Tnw)
* ▶️ [Traducir libros desde cualquier idioma con Calibre, fácil!!!!](https://www.youtube.com/watch?v=K2SRzjSc3Xk)
* [Przetłumacz sobie e-booka! Wtyczka Ebook Translator do Calibre używa ChatGPT, DeepL lub Google i radzi sobie bardzo dobrze](https://swiatczytnikow.pl/przetlumacz-sobie-e-booka-wtyczka-ebook-translator-do-calibre-uzywa-chatgpt-deepl-lub-google-i-radzi-sobie-bardzo-dobrze/)
* [Tradução automatizada de arquivos pelo Calibre](https://ciceroog.medium.com/tradu%C3%A7%C3%A3o-automatizada-de-arquivos-pelo-calibre-71210b234be)

---

## Installation

Please make sure __[Calibre](https://calibre-ebook.com/)__ is installed on your OS, and install the plugin via either ways below:

__[ Install from Calibre ]__

1. Click Calibre Menu __[Preference... → Plug-ins → Get new plugins]__.
2. Select Ebook Translator from the plugin list, and click __[Install]__.
3. Reboot Calibre.

__[ Load from file ]__

1. Download the plugin zip file from __[https://translator.bookfere.com](https://translator.bookfere.com)__ (you can either choose __Stable Version__ or __Rolling Version__).
2. Click Calibre Menu __[Preference... → Plug-ins → Load plug-in from file]__, and choose the zip file you downloaded.
3. Reboot Calibre.

If the "Translate Book" plugin is not showing up on Calibre menu, you need to add it from __[Preference... → Toolbars & menus]__, choose __[The main toolbar]__, find the plugin and click __[>]__, and __[Apply]__.

---

## Usage

__[Advanced Mode]__

1. Choose the ebook and enter "Advanced Mode" by either:
    * clicking "Advanced Mode" from the drop-down list of the plugin icon
    * clicking the plugin icon button if "Advanced Mode" is your Preferred Mode in General Setting
2. Select the Input Format and Target Language if needed, and click __[START]__.
3. [Optional] Click __[Delete]__ button to delete the selected paragraph if you don't need to translate it. 
4. Translate the ebook by either:
    * clicking __[Translate Selected]__ button to translate the selected paragraph
    * clicking __[Translate All]__ button to translate the whole ebook
5. [Optional] After translation completed, check the "Review" area at right, edit the translation result at bottom and click __[SAVE]__ if you need to modify the text. 
6. Click __[Output]__ button at the top right to save the ebook. The output process will be taken over by Calibre Jobs.

__[ Batch Mode ]__

1. Choose the ebook(s) and enter "Batch Mode" by either:
    * clicking "Batch Mode" from the drop-down list of the plugin icon
    * clicking the plugin icon button if "Batch Mode" is your Preferred Mode in General Setting
2. Modify the eBook title if needed for generating the output filename.
3. Select the Target Language (and Output Format if needed).
4. Click __[TRANSLATE]__ button.

After that, you can check the translation process by clicking "Jobs" at the bottom right. Double clicking the job item, you can check the real-time translation log from the window it prompts.

---

## Cache Manager

You can enter "Cache Manager" window via either ways below:

* Click "Cache" from the drop-down list of the plugin icon
* Follow the "Manage" link from the Cache setting of the plugin

__[ Cache Path ]__

* __Choose__: Specify an empty folder to save all caches of the translated data. After that, not only will the old cache files (.db) be moved to the new path, but the future generated caches will also be saved here too
* __Reset__: Move all cache files back to the default folder. In future, the translated data will be saved in the default folder
* __Reveal__: Open the cache folder

__[ Cache Data ]__

* __Clear All__: Delete all caches
* __Delete__: Delete the selected cache file(s)

You can also delete selected cache file(s) via context menu.

---

## Settings

You can customize the plugin through "General", "Engine" and "Content" panels.

### General

__[ Preferred Mode ]__

* __Advanced Mode__: This mode provides additional options for the translation process, allowing for more control and customization.
* __Batch Mode__: This mode allows users to translate multiple ebooks at one time, streamlining the translation process and saving time.

__[ Output Path ]__

* __Library__ [default]: After the ebook is translated, it will be placed in Calibre library
* __Path__: After the ebook is translated, it will be stored in the specified directory

__Why can't I find the translated ebooks?__ On Windows, there is a feature called "__[Storage Sense](https://support.microsoft.com/en-us/windows/manage-drive-space-with-storage-sense-654f6ada-7bfc-45e5-966b-e24aded96ad5#ID0EBD=Windows_11)__" that may cause this problem, as it automatically cleans up temporary files of long-running programs. You can try turning it off or specifying a directory to store temporary files for Calibre using its environment variable `CALIBRE_TEMP_DIR`.

__[ Preferred Format ]__

* __Input Format__ [default EBOOK SPECIFIC]: Set the preferred input format for ebook
* __Output Format__ [default EPUB]: Set the preferred output format for ebook

__[ Merge to Translate ]__

* __Enable__ [default unchecked]: Enable to merge to translate

You can specify the number of characters to translate at one time, default value is 1800.

__[ HTTP Proxy ]__

* __Enable__ [default unchecked]: Enable network proxy
* __Host__: IP or domain name
* __Port__: Range 0-65536
* __Test__: Test the connectivity of proxy

If your HTTP proxy requires a username or username with a password, you can append this information to the IP or domain followed by `@`, for example, `username@127.0.0.1` or `username:password@127.0.0.1` (using `:` to concatenate username and password).

__[ Cache ]__

* __Enable__ [default checked]: Enable to cache the translated content

Enabling the caching function can avoid re-translation of the translated content after request failure or network interruption. 

To clear/delete cache or customize the cache path, you can follow the "Manage" link aside to enter "Cache Manager" window.

__[ Job Log ]__

* __Show translation__ [default checked]: The translation content will be displayed in real time from the respective log window of the translation job

__[ Notification ]__

* __Enable__ [default checked]: Enable showing notification once translation was completed.

__[ Search Paths ]__

One path per line. This plugin will search for external programs using these paths.

### Engine

__[ Translation Engine ]__

* __Google (Free)__ [default]: Free translation engine
* __Google (Basic)__: API key required ([obtain](https://console.cloud.google.com/apis/credentials))
* __Google (Basic) ADC__: Set up ADC required ([instruction](https://cloud.google.com/docs/authentication/provide-credentials-adc))
* __Google (Advanced) ADC__: Set up ADC required ([instruction](https://cloud.google.com/docs/authentication/provide-credentials-adc))
* __ChatGPT (OpenAI)__: API key required ([obtain](https://platform.openai.com/account/api-keys))
* __ChatGPT (Azure)__: API key required ([obtain](https://azure.microsoft.com/en-us/free/))
* __Gemini Pro__: API key required ([obtain](https://aistudio.google.com/app/apikey))
* __Claude (Anthropic)__: API key required ([obtain](https://console.anthropic.com/account/keys))
* __DeepL__: API key required ([obtain](https://www.deepl.com/pro?cta=header-pro-button/))
* __DeepL (Pro)__: API key required ([obtain](https://www.deepl.com/pro?cta=header-pro-button/))
* __DeepL (Free)__: Free translation engine
* __Microsoft Edge (Free)__: Free translation engine
* __Youdao__: APP key and secret required ([obtain](https://ai.youdao.com/console/#/app-overview/create-application))
* __Baidu__: APP id and key required ([obtain](https://api.fanyi.baidu.com/register))
* __[Custom]__: Customize your own translation engine

Except for Google(Free) and DeepL(Free), who does not require an API key, other built-in translation engines require you to register a corresponding account and pay to obtain an API key.

DeepL (Pro) and DeepL (Free) pertain to the DeepL API plan, distinct from the DeepL plan that includes Advanced and Ultimate options. Consequently, it is not possible to utilize them within the plugin like other CAT tools supported by DeepL.

If you intend to use the Basic or Advanced version of Google translation engine with Application Default Credentials (ADC), you have to install the __[Google Cloud CLI](https://cloud.google.com/sdk/docs/install-sdk)__ on your operating system and ensure that the `gcloud` command is working properly. And then __[Set up Application Default Credentials](https://cloud.google.com/docs/authentication/provide-credentials-adc)__. For more information, please refer to the __[Google Cloud Translate documentation](https://cloud.google.com/translate/docs/setup)__.

If you opt for a paid translation engine, we recommend you to refer to its official documentation for pricing rules. For example, ChatGPT uses its official tool, __[Tokenizer](https://platform.openai.com/tokenizer)__, to estimate the number of tokens required to translate a given amount of text in order to provide a cost estimate.

You can click the __[Test]__ button to test the selected translation engine. If translation engine provides quota information, it will be displayed at the bottom of Test Translation Engine window.

Click the __[Custom]__ button, you will enter the "Custom Translation Engine" interface, where you can add, delete and configure a translation engine.

The data to configure a custom translation engine is in JSON format. Each time you add a new custom translation engine, a data template, as shown below, will be displayed for your reference:

```json
{
    "name": "New Engine - 36e05",
    "languages": {
        "source": {
            "Source Language": "code"
        },
        "target": {
            "Target Language": "code"
        }
    },
    "request": {
        "url": "https://example.api",
        "method": "POST",
        "headers": {
            "Content-Type": "application/json"
        },
        "data": {
            "source": "<source>",
            "target": "<target>",
            "text": "<text>"
        }
    },
    "response": "response"
}
```

The above data template contains 4 name/value pairs, which will be explained as below. You can update the template as needed.

* `name`: The name of the translation engine displayed on the UI, for example, Bing.
* `languages`: The language codes supported by the translation engine. The format is `{'Language Name': 'language code'}`. Please refer to the documentation of the translation engine API for details. You can also specify the source language and target language respectively.
    * `source`: The source language. The format is the same as for languages.
    * `target`: The target language. The format is the same as for languages.
* `request`: Request data, including the following name/value pairs:
    * `url`: The API URL, as specified in the documentation of the translation engine API.
    * `method`: The request method (optional), with a default value of `GET`.
    * `headers`: The request header (optional). You can refer to the documentation of the translation engine API for details.
    * `data`: Request data, can be either a JSON object which will be encoded and sent as `application/x-www-form-urlencoded` data or a string which will be sent as is. If you use a string you should also set the `Content-Type` header appropriately, e.g. `Content-Type: application/json`. It includes 3 built-in variables: `<source>`, `<target>`, and `<text>`. `<source>` and `<target>` correspond to the language codes set earlier, and can be ignored if not needed; `<text>` refers to the original text sent to the translation engine, which must be included to save. Please refer to the documentation of the translation engine API for details.
* `response`: The expression used to parse the response data to obtain the translation text. The response data is included in the `response` variable, which is a __[JSON](https://docs.python.org/3/library/json.html#encoders*and*decoders)__ object (if the response from the translation engine is in JSON format) or an __[Element](https://lxml.de/apidoc/lxml.etree.html#lxml.etree.ElementBase)__ object of lxml (if the response from the translation engine is in XML format).

Once you have completed the data for the custom translation engine, you can click the __[Verify]__ button to check whether the data format is valid, and click the __[Save]__ button to save all the changes.

__[ Preferred Language ]__

* __Source Language__ [default Auto detect]: Set the preferred source language.
* __Target Language__ [default UI language]: Set the preferred target language.

__[ HTTP Request ]__

* __Concurrency limit__ [default 1 for ChatGPT & DeepL(Free), 0 for other engines]: The number of concurrent requests. If set to 0, no limit
* __Interval (seconds)__ [default 20 for ChatGPT, 1 for DeepL(Free), 0 for other engines]: The time interval to request translation engine
* __Attempt times__ [default 3]: The number of times to attempt if failed to request translation engine
* __Timeout (seconds)__ [default 10]: The timeout for single request to translation engine

__[ Abort Translation ]__

* [default 10]: The number of consecutive errors to abort translation. After the specified number of error occurs, the translation process will stop. If set to 0, the translation process will not stop but continue until all work is completed

A single request to translation engine can last up to the specified timeout seconds. After the timeout, it will retry according to the specified attempt times, and the waiting time for each retry will be gradually increased. 

We recommend increasing the 'Interval' to an appropriate value when translation interruptions occur with denial of service.

__[ Tune ChatGPT ]__

* __Prompt__: Customize the prompt to do the translation work
* __Endpoint__: The URL that provided by ChatGPT API
* __Model__: Select the model from different capabilities and price points
* __Sampling__: Choose to use specific temperature or top_p of OpenAI API
* __Stream__: Check to enable streaming text like in ChatGPT

For more details, please refer to __[ChatGPT API reference](https://platform.openai.com/docs/api-reference/completions)__ and __[Azure OpenAI reference](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/reference#chat-completions)__.

__[ Tune Gemini ]__

* __Prompt__: Customize the prompt to do the translation work
* __temperature__: Controls the randomness of the output
* __topP__: The maximum cumulative probability of tokens to consider when sampling
* __topK__: The maximum number of tokens to consider when sampling

For more details, please refer to __[Gemini Docs](https://ai.google.dev/docs)__ and __[Gemini API reference](https://ai.google.dev/api)__.

__[ Tune Claude ]__

* __Prompt__: Customize the prompt to do the translation work
* __Endpoint__: The URL that provided by Claude API
* __Model__: Select the model from different capabilities and price points
* __temperature__: Controls the randomness of the output
* __Sampling__: Choose to use specific temperature or top_p of Claude API
* __Stream__: Check to enable streaming text like in ChatGPT

For more details, please refer to __[Claude API reference](https://docs.anthropic.com/claude/reference).

### Content

__[ Translation Position ]__

* __Below original__ [default]: Add the translation text after original text
* __Above original__: Add the translation text before original text
* __Right to original__: Add the translation text to the right of the original text
* __Left to original__: Add the translation text to the left of the original text
* __With no original__: Add the translation text and delete original text

When you choose the right or left position, you can customize the column gap method:

* __Percentage__ [default 10]: Set the column gap width as a percentage of the horizontal page width.
* __Space count__ [default 8]: Use the specified number of non-breaking spaces as the column gap.

__[ Original Text Color ]__

* __Color Value__: CSS color value, e.g. #666666, grey, rgb(80, 80, 80)

__[ Translation Text Color ]__

* __Color Value__: CSS color value, e.g. #666666, grey, rgb(80, 80, 80)

You can click the __[Select]__ button to select a color from color palette, or enter the color value manually. Please refer to "__[color value](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)__" on MDN documentation for details. If left blank no customized color will be applied.

__[ Translation Glossary ]__

* __Enable__ [default unchecked]: Enable to use the selected translation glossary file

A translation glossary serves to define precise translations for particular terms and to direct the translation engine to exclude specific terms from translation.

The glossary file is a plain text file with extension .txt. It has the following format: if a term requires a specific translation, it is presented as a pair of two lines, the first one with the original term and the second one with its translation; If a term needs to be ignored in translation, it is presented as a single line per term. The groups of terms are separated by a blank line.

<pre>La Torre Eiffel
The Eiffel Tower

La Estatua de la Libertad</pre>

__[ Priority Element ]__

__[CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)__ for priority elements. One rule per line. e.g. `section`, `#content`, `div.portion`. Namely, stop futher extraction once elements match these rules.

__[ Ignore Element ]__

__[CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)__ for ignoring elements. One rule per line. e.g. `table`, `table#report`, `table.list`. Namely, Do not translate elements that match these rules.

__[ Ignore Paragraph ]__

Do not translate extracted elements that match these rules.

* Scope
    * __Text only__ [default]: Matches only the text
    * __HTML element__: Matches the entire HTML element
* Mode
    * __Normal__ [default]: Exclude paragraph by keyword (one keyword per line)
    * __Normal (case-sensitive)__: Exclude paragraph by case-sensitive keyword (one keyword per line)
    * __Regular Expression__: Exclude paragraph by Regular Expression rule (one rule per line)

For regular expression syntax, please refer to "__[Regular Expression Syntax](https://docs.python.org/3/library/re.html#regular-expression-syntax)__" on Python documentation.

__[ Reserve Element ]__

__[CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)__ for keeping elements. One rule per line. e.g. `table`, `table#report`, `table.list`. Namely, keep elements that match these rules for extraction.

__[ Ebook Metadata ]__

* __Metadata translation__ [default unchecked]: Translate all of the metadata information.
* __Language Mark__ [default unchecked]: Append the target language to the metadata title.
* __Language Code__ [default unchecked]: Replace the language in metadata with "Target Language".
* __Append Subjects__: Add the specified subjects to metadata (one subject per line).