# Lightweight Configuration Center Component based on Gitee

## Configuration Description
| Configuration Item | Description | Example |
| ------------ | ------------ | ------------ |
| codest.config.gitee.url | Gitee repository Open API configuration file resource address | https://gitee.com/api/v5/repos/codest-c/project-name/contents/module-name/server.properties |
| codest.config.gitee.token | Gitee Access Token | Generated in Settings - Personal Access Tokens |
| codest.config.provider | Custom remote configuration reader class. Implements the `RemoteConfigProvider` interface. Has the highest priority; once configured, automatic Gitee resource reading will no longer be executed | xxx.xxx.xxx.xxxProvider |

## Configuration Reload
```
// Inject RefreshConfigExecutor
private final RefreshConfigExecutor executor;
// Call the configuration refresh method
executor.execute();
```
You can decide the trigger method for refreshing configurations, such as manually triggering via a web interface or using a scheduled task.
