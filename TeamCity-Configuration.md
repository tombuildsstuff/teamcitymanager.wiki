TeamCity Configuration
=========


## Possible Setting Values

### Configuration Directory (ConfigurationDirectory)
The Directory which is used to store the configuration values

Required: true
Suggested Value: "C:\configuration\teamcity\"


### TeamCity Server URL (TeamCity.ServerUrl)
TBD

Required: true

### TeamCity Requires SSL (TeamCity.UseSSL)
TBD

Required: true

### TeamCity Username (TeamCity.Username)
TBD

Required: true

### TeamCity Password (TeamCity.Password)
TBD

Required: true


<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="ConfigurationDirectory" value="<%= @configDirectory %>" />
    <add key="TeamCity.Password" value="<%= @teamcityPassword %>" />
    <add key="TeamCity.ServerUrl" value="<%= @teamcityServer %>" />
    <add key="TeamCity.UseSsl" value="<%= @teamcityUsesSsl %>" />
    <add key="TeamCity.Username" value="<%= @teamcityUsername %>" />
  </appSettings>
</configuration>
