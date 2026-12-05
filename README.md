# ai-engineering-course
## Troubleshooting

### 'ascii' codec can't encode characters

**Что видел:** ошибка при запуске со сломанным ключом.
**Почему:** в `GIGACHAT_CREDENTIALS` попали русские буквы, а ключ уходит в HTTP-заголовок, где допустима только латиница.
**Что сделал:** вернул настоящий ключ. Убедился, что благодаря fallback скрипт не упал, а ответил через `[HuggingFace]`.

### ModuleNotFoundError: No module named 'gigachat'

**Что видел:** при запуске `python llm_client.py` — ошибка, что модуль не найден.
**Почему:** виртуальное окружение не было активировано, пакеты стояли в системном Python.
**Что сделал:** активировал `.venv` командой `.venv\Scripts\activate` и установил зависимости заново.

### 404 No such model от GigaChat

**Что видел:** при запуске `generate_corpus.py` — ошибка `404 No such model`, скрипт падал на первом же батче.

**Почему:** в новой версии SDK `gigachat` (0.2.1) модель нужно указывать
явно в запросе `client.chat({"model": "..."})`. Старое значение `"GigaChat"` на новом хосте `api.giga.chat` не поддерживается — отсюда 404.

**Что сделал:** узнал список доступных моделей через `client.get_models()`, заменил в `ask_model` строку `"model": "GigaChat"` на `"model": "GigaChat-2"`. После этого генерация прошла.