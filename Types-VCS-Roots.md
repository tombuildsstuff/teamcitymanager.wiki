VCS Roots
==========

Defines the VCS Root which is used against in one or more Build Configurations.

TeamCity Manager currently only supports Git VCS roots - using either the Anonymous or Private Key files.

## Properties

### Name (name)
The friendly name for this VCS Root

Required: true

### Authentication (authentication)
The authentication type which is used for this VCS root.

Required: true

Possible Values: 'PrivateKeyFile' or 'Anonymous' (you sure as hell shouldn't be using HTTP Auth!)

### Repository Type (type)
The type of repository used for this VCS root.

Required: true

Possible Values: 'Git'

### Repository URL (repositoryUrl)
The url where this repository is hosted.

Required: true

### Repository Branch (branch)
The branch which should be used within this repository (i.e. master / develop)

Required: true

### Private Key File Path (privateKeyFilePath) *optional*
The path on the local (TC Agent) file system where the Private Key file - used to clone the repository - can be found.

Required: false

### Private Key Password (privateKeyPassword) *optional*
The password which is used to protect the Private Key File defined in the Private Key File Path.

Required: false (only if the privateKeyFilePath is defined)


## Sample Files
### VCS Root Sample using SSH Authentication via a Private Key File
File: '/vcs-roots/sekret-project.json'

```
{
  "name": "Sekret Project",
  "type": "Git",
  "settings": {
    "authentication": "PrivateKeyFile",
    "branch": "master",
    "privateKeyFilePath": "C:\config\ssh_keys\id_rsa.priv",
    "privateKeyPassword": "1t5@s3kR3t",
    "repositoryUrl": "git@github.com/sekret/sekretproject.git",
  }
}
```

### VCS Root Sample using Anonymous Authentication
File: '/vcs-roots/simple-data.json'

```
{
  "name": "Simple.Data GitHub",
  "type": "Git",
  "settings": {
    "authentication": "Anonymous",
    "branch": "master",
    "repositoryUrl": "https://github.com/markrendle/Simple.Data.git",
  }
}
```
