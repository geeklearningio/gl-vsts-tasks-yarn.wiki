With this task, you can stop an Azure Web App, or one of its slot, using an Azure Resource Manager Service Endpoint.

## Requirements

You should have [Setup an Azure Resource Manager Endpoint](https://github.com/geeklearningio/gl-vsts-tasks-azure/wiki/How-to-Setup-an-Azure-Resource-Manager-Endpoint) to use this task.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Add-Tasks.png)

You will find the task in the "Deploy" category.

## Configuration

![Configure-Yarn](https://github.com/geeklearningio/gl-vsts-tasks-azure/blob/master/Extension/Screenshots/Configure-Yarn.png)

### General

* **Project Directory** - Directory where you want to execute yarn.
* **Arguments** - (Optionnal) state your additionnal arguments here.

### Install Options

* **Production Install** - (Optionnal) If checked, it appends `--production`