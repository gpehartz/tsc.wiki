To override a preconfigured configuration in your development environment the use of environment variables is the preferred way. The convention that ASP.NET uses is to separate configuration keys with a colon. If you want to override the value of UsePersistenRepos in ApplicationDependencies section define an environment variable named `ApplicationDependencies:UsePersistenRepos`.

**Example**: `set ApplicationDependencies:UsePersistenRepos=false`

**Note**: some environments do not allow colons in environment variables names. In this case you can use two underscores instead, like `ApplicationDependencies__UsePersistenRepos`.
ASP.NET treats environment variables as case-insensitive, so `APPLICATIONDEPENDENCIES:USEPERSISTENREPOS` is equivalent to `applicationdependencies:usepersistenrepos`.