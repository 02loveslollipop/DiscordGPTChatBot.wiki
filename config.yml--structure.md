The configuration, keys, command names and answer text are saved on the YAML file ``config.yml`` , this allows to customize in several ways the bot, or use it in other languages.

# Bot Node (bot):

* ``name`` (String): Represent the name of the bot (default value = "chat bot")
* ``token`` (String): Saves the Discord bot token, it can be obtain in the [Discord Developer Portal](https://discord.com/developers/applications)
* ``prefix`` (String): Represent the prefix that will be use in all the commands (default value = "chatbot")
* ``use_short_prefix`` (Boolean): Represent if the bot will allow the use of a short prefix, if True all the commands will be able to be executed useing the prefix annd the short prefix (default value = True)
* ``short_prefix`` (String): Represent the short prefix that will be use in all the commands if ``use_short_prefix = True`` (default value = "cb")
* ``use_copypasta`` (Boolean): Represent if copypasta command wil be activated, if True the command will be available (default value = True)
* ``use_ask_tts`` (Boolean): Represent if ask.tts command wil be activated, if True the command will be available (default value = True)

# OpenAI node (open_ai):

* ``token`` (String): Saves the OpenAI private key, it can be obtain in the [View API Keys](https://platform.openai.com/account/api-keys)
* ``model`` (String): Represent the OpenAI model that wil be use for the Chat bot, currently only ``gpt-3.5-turbo`` is available for chat completition, ``gpt-4`` could be available through regist in the [GPT-4 API waitlist](https://openai.com/waitlist/gpt-4-api)
* ``role`` (String): Is the role that will be give to the GPT model to change it's behavior, it can contains data that you want the bot to remember, but sometimes the model does not take this data into account, so it is necessary to use [Fine-tuning](https://platform.openai.com/docs/guides/fine-tuning)

