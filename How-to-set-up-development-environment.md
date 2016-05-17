## Ways to override configuration entries

### 1. Use of config.user.json
In the Startup class the configuration builder optionally loads a `config.user.json` file where the required configuration values could be overrided. The `config.user.json` file is git-ignored, so it wont be added to the source-control, therefore it could be use to set up developer (user) specific configuration overrides. 

**Note**: since the `config.user.json` file won't be fetched from the source-control, it should be created manually.

### 2. Use of environment variables. 
The convention that ASP.NET uses is to separate configuration keys with a colon. If you want to override the value of UsePersistenRepos in ApplicationDependencies section define an environment variable named `ApplicationDependencies:UsePersistenRepos`.

**Example**: `set ApplicationDependencies:UsePersistenRepos=false`
The environment variables could be also set in the Project's properties page (debug tab).

**Note**: some environments do not allow colons in environment variables names. In this case you can use two underscores instead, like `ApplicationDependencies__UsePersistenRepos`.
ASP.NET treats environment variables as case-insensitive, so `APPLICATIONDEPENDENCIES:USEPERSISTENREPOS` is equivalent to `applicationdependencies:usepersistenrepos`.