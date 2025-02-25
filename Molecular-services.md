# List of all Molecular Services

an uncomplete list of all services accessible by the moleculer backend

## Services

### Memory Services

Services modified or created by memory.

- [public-posts](https://github.com/outlaw-dame/memory/wiki/Molecular-services#public-posts)

#### public-posts

Service to get Posts from the OpenSearch Instance

### External Services

Services not maintained and not modified by memory.

#### Groups

- [Auth](https://github.com/outlaw-dame/memory/wiki/Molecular-services#Auth)
- [User Actions](https://github.com/outlaw-dame/memory/wiki/Molecular-services#user-actions)

| Name | Group | Description |
| ---  | ---    | ---   |
| [auth.account](https://github.com/outlaw-dame/memory/wiki/Molecular-services#authaccount) | Auth | Handles Sign-in and Signup.  |
| [pod-outbox](https://github.com/outlaw-dame/memory/wiki/Molecular-services#pod-outbox) | User Actions | Used to post as a user |
| [jsonld.context](https://github.com/outlaw-dame/memory/wiki/Molecular-services#jsonldcontext) |
| [activitypub.outbox](https://github.com/outlaw-dame/memory/wiki/Molecular-services#activitypuboutbox) | | Used to directly interact with the outbox of an user |
|$node||
|access-description-sets||
|access-grants||
|access-needs||
|access-needs-groups||
|activitypub||
|activitypub.activity||
|activitypub.actor||
|activitypub.api||
|activitypub.collection||
|activitypub.collections-registry||
|activitypub.follow||
|activitypub.inbox||
|activitypub.like||
|activitypub.object||
|activitypub.reply||
|activitypub.side-effects||
|actors||
|api||
|apigateway||
|app||
|app-registrations||
|app.registration||
|class-descriptions||
|core||
|data-grants||
|jsonld||
|jsonld.api||
|jsonld.document-loader||
|jsonld.parser||
|keys||
|keys.container||
|keys.migration||
|keys.public-container||
|ldp||
|ldp.api||
|ldp.container||
|ldp.link-header||
|ldp.registry||
|ldp.remote||
|ldp.resource||
|memoryapi||
|nodeinfo||
|ontologies||
|pod-activities-watcher||
|pod-collections||
|pod-containers||
|pod-notifications||
|pod-permissions||
|pod-resources||
|pod-wac-groups||
|public-posts||
|signature||
|signature.keypair||
|signature.proxy||
|solid-notifications.listener||
|sparqlEndpoint||
|timer||
|translator||
|triplestore||
|triplestore.dataset||
|webacl||
|webacl.group||
|webacl.resource||
|webfinger||
|webid||

#### Auth

##### auth.account

###### Actions

| Name | description | parameters | modified |
| --- | --- | --- | --- |
| create | Creates a new account. Must provide either username or email | (uuid: string, username?: string, password: string, email?: string, webId: string) | :red_circle:  |
| attachWebId | attaches a WebID to an account  | (accountUri: string, webId: string) | :red_circle:  |
| verify | verify if username and password is correct  | (username: string, password: string) | :red_circle:  |
| usernameExists | check if username exists in the current pod  | (username: string) | :red_circle:  |
| emailExists | check if email exists in the current pod  | (email: string) | :red_circle:  |
| find | searches for accounts that are not tombstones  | can be everything that is contained by the account | :red_circle:  |
| findByUsername | searches for accounts by username  | (username: string) | :red_circle:  |
| findByWebId | searches for accounts by WebID  | (WebId: string) | :red_circle:  |
| findByEmail | searches for accounts by Email  | (Email: string) | :red_circle:  |
| setPassword | updates password of a WebID  | (webid: string, password: string) | :red_circle:  |
| setNewPassword | updates password when the given token is the same as resetPasswordToken | (webid: string, password: string, token: string) | :red_circle:  |
| generateResetPasswordToken | sets a password reset token for a WebID  | (webId: string) | :red_circle:  |
| findDatasetByWebId | searches account by given WebID or the meta WebID and returns the username  | (webId: string) | :red_circle:  |
| findSettingsByWebId | returns the `email` and `preferredLocale` of an account by webId  | (webId: string) | :red_circle:  |
| updateAccountSettings | update email and password. WebID is taken from meta  | (currentPassword: string, email: string, newPassword: string) | :red_circle:  |
| deleteByWebId | completely remove an account from DB | (webId: string) | :red_circle:  |
| setTombstone | sets all values of an account to undefined except for `webId`, `username` and `deletedAt`  | (webId: string) | :red_circle: |


###### Methods

| Name | description | parameters | modified |
| --- | --- | --- | --- |
| isValidUsername | Check if a given username is not reserved, a swearword, does not include unwanted characters and does not already exist | (ctx, username: string): Promise<true> | :green_circle: <br/> Added slur detection |
| hashPassword | returns a hash for a given password | (password: string) => Promise<string> | :red_circle: |
| comparePassword | compares a password to a hash | (password: string, hash: string) => Promise<boolean> | :red_circle: |
| generateResetPasswordToken | returns a random hash | () => Promise<string> | :red_circle: |

#### User Actions

##### pod-outbox

also mentioned in the [Activity Pod Docs](https://docs.activitypods.org/app-framework/backend/posting-as-the-user/)

###### Actions

| Name | description | parameters | modified |
| --- | --- | --- | --- |
| post | Posting as the given user | (activity, actorUri: string) | :red_circle: |

#### Other

##### jsonld.context

##### Actions

| Name | description | parameters | modified |
| --- | --- | --- | --- |
| get | gets a default context | () => string[] | :red_circle: |
| getLocal | | () => unknown | :red_circle: |
| merge | | | :red_circle: |
| parse | | | :red_circle: |
| validate | | | :red_circle: |

##### activitypub.outbox

###### Actions

| Name | description | parameters | modified |
| --- | --- | --- | --- |
| post | post to the given collection | (collectionUri, username, ... activity) => unknown | :red_circle: |
| updateCollectionsOptions | | (dataset: unknown) => void | :red_circle: |

###### Methods

| Name | description | parameters | modified |
| --- | --- | --- | --- |
| isLocalActor | checks if uri starts with baseUri | (uri: string) => boolean | :red_circle: |
| localPost | | (recipients: unknown, activity: unknown) => { success, failures } | :red_circle: |

####### Queues

- remotePost


