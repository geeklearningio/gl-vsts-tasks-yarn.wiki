With this task, you can invoke yarn.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-yarn/blob/master/Extension/Screenshots/Add-Tasks.png)

You will find the task in the "Utility" category.

## Configuration

![Configure-Yarn](https://github.com/geeklearningio/gl-vsts-tasks-yarn/blob/master/Extension/Screenshots/Configure-Yarn.png)

### General

* **Project Directory** - Directory where you want to execute yarn.
* **Arguments** - (Optionnal) state your additionnal arguments here.

### Install Options

* **Production Install** - (Optionnal) If checked, it appends `--production`

### Yaml Build

Using specified feed:
```yaml
- task: geeklearningio.gl-vsts-tasks-yarn-dev.yarn-task.Yarn@3
  displayName: 'Custom Package in Custom Feed Directly Specified'
  inputs:
    projectDirectory: src/YarnCustomPackageNoNpmRc
    arguments: --verbose
    customRegistry: useFeed
    customFeed: '00000000-0000-0000-0000-000000000000'
```

Or using `.npmrc`:
```yaml
- task: geeklearningio.gl-vsts-tasks-yarn-dev.yarn-task.Yarn@3
  displayName: 'Custom Package in Custom Feed Directly Specified'
  inputs:
    projectDirectory: src/YarnCustomPackageNoNpmRc
    arguments: --verbose
```