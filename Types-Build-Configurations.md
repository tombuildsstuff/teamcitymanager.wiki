Build Configurations
==========

Defines a given Build Configuration - situated within a project.

A Build Configuration may have:
 * 0 or more [Build Steps](Types-Build-Configurations-Build-Steps)
 * 0 or more [Build Triggers](Types-Build-Configurations-Build-Triggers)
 * 0 or more [VCS Roots](Types-VCS-Roots)

## Properties

### Name (name)
The friendly name for this Build Configuration

Required: true

### Project (project)
The name of the Project which contains this Build Configuration

Required: true

### Build Steps (steps)
An array of Build Steps which are executed as part of this build.

The ordering is defined based on the order in the array.

See the break-out page on [Build Step Types](Types-Build-Configurations-Build-Steps) for more details.

Required: true (but can be an empty array)

### Build Triggers (triggers)
An array of Build Triggers which affect this Build Configuration.

See the break-out page on [Build Triggers](Types-Build-Configurations-Build-Triggers) for more details.

Required: true (but can be an empty array)

### VCS Roots (vcsRoots)
An array of [VCS Roots](Types-VCS-Roots) which apply to this Build Configuration.

This is an array of the VCS Root Friendly Names - as defined in the [VCS Roots Specification](Types-VCS-Roots).

Required: true (but can be an empty array)


## Sample File

### Empty Build Configuration *no build steps, triggers or vcs roots*
File: '/projects/empty-build-configuration.json'

`
{
  "name": "Empty Build Configuration",
  "project": "Foo",
  "steps": [],
  "triggers": [],
  "vcsRoots": []
}
`


### Build Configuration with a Single Build Step *1 build step - no triggers or vcs roots*
File: '/projects/simple-backup-compile-using-msbuild.json'

`
{
  "name": "1) Compile using MSBuild",
  "project": "Simple.Backup"
  "steps": [
    {
      "name": "1) Compile Project..",
      "type": "MSBuild",
      "settings": {
        "architecture": "x86",
        "msbuildVersion": "v12.0",
        "solutionName": "Simple.Data.sln",
        "toolsVersion": "v12.0"
      }
    }
  ],
  "triggers": [],
  "vcsRoots": []
}
`


### Build Configuration with a Single Build Step and a VCS Trigger *1 build step and 1 triggers - no vcs roots*
File: '/projects/simple-backup-compile-using-msbuild.json'

`
{
  "name": "1) Compile using MSBuild",
  "project": "Simple.Backup"
  "steps": [
    {
      "name": "1) Compile Project..",
      "type": "MSBuild",
      "settings": {
        "architecture": "x86",
        "msbuildVersion": "v12.0",
        "solutionName": "Simple.Data.sln",
        "toolsVersion": "v12.0"
      }
    }
  ],
  "triggers": [
    {
      "type": "vcs",
      "settings": { }
    }
  ],
  "vcsRoots": []
}
`
### Build Configuration with a Single Build Step, a VCS Trigger and a VCS Root
File: '/projects/simple-backup-compile-using-msbuild.json'

`
{
  "name": "1) Compile using MSBuild",
  "project": "Simple.Backup"
  "steps": [
    {
      "name": "1) Compile Project..",
      "type": "MSBuild",
      "settings": {
        "architecture": "x86",
        "msbuildVersion": "v12.0",
        "solutionName": "Simple.Data.sln",
        "toolsVersion": "v12.0"
      }
    }
  ],
  "triggers": [
    {
      "type": "vcs",
      "settings": { }
    }
  ],
  "vcsRoots": [ "Simple.Data GitHub" ]
}
`
