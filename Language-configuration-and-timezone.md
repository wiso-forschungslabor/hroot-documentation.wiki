### Language configuration

The user interface of hroot can be used in different languages. At the moment, we provide an english and a german translation. Configuration of the languages can be changed in the file `config/application.rb`.

First you can provide a list of locales the user can choose:

    config.locales = [:en, :de]
    config.locale_names = {:en => 'English (en)', :de => 'Deutsch (de)'}

If you only want to provide an english user interface, change this to

    config.locales = [:en]
    config.locale_names = {:en => 'English (en)'}

You can set the default locale with

    config.i18n.default_locale = :en   # english as default

or

    config.i18n.default_locale = :de   # german as default

When the users visits hroot for the first time, the default locale is chosen. The language choice of the user is stored in a cookie, in case the user opts for a different locale.

### Time zone of the server

You can set the timezone of the server with

    config.time_zone = 'Berlin'

You can run `rake time:zones:all` to see all possible time zone values.