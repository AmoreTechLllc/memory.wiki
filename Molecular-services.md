# List of all Molecular Services

an uncomplete list of all services accessible by the moleculer backend

## Services

### Memory Services

Services modified or created by memory.


### External Services

Services not maintained and not modified by memory.

#### Groups

- [Auth](https://github.com/outlaw-dame/memory/wiki/Molecular-services#Auth)

| Name | Group | Description |
| ---  | ---    | ---   |
| [auth.account](https://github.com/outlaw-dame/memory/wiki/Molecular-services#auth.account) | Auth | |

#### Auth

##### auth.account

###### Actions

| Name | descripton | params | modified |
| --- | --- | --- | --- |
| create | | (uuid: string, username: string, password: string, email: string, webId: string) | :red_circle:  |

###### Methods

| Name | descripton | params | modified |
| --- | --- | --- | --- |
| isValidUsername | Check if a given username is not reserved, a swearword, does not include unwanted characters and does not already exist | (ctx, username: string) | :green_circle: |




