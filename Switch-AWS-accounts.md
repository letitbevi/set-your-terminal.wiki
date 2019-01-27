# Switch to different AWS accounts with ease

Prerequisite:
1. Install awscli
2. Install gimme-aws-creds

## Initialize ~/.aws/credential

```
[default]

[<MY_PROFILE_NAME>]
```

## Initialize ~/.aws/config

```
[default]
region=eu-west-1 # choose a proper region
output=json

[profile <MY_PROFILE_NAME>]
region=eu-west-1 # choose a proper region
output=json
```
NOTE: awcli will raise an error if you only write [<YOUR_PROFILE_NAME>] in ~/.aws/config


## Install awsp 
Installl awsp via: https://github.com/johnnyopao/awsp and follow the steps


## How to run

`gimme-aws-creds` can update the credentials
```
# Update the credentials of default
gimme-aws-creds 

# Update the credentials of <MY_PROFILE_NAME>
gimme-aws-creds -p <MY_PROFILE_NAME>
```
`awsp` shows which aws account is currently activated

