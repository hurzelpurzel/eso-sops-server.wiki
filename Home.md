# Welcome to the Wiki of eso-sops-server!

eso-sops-server is a webhook backend for [External Secret Operator](https://external-secrets.io/latest/)
  tp expose [Mozilla Sops](https://github.com/getsops/sops) encrpyted secrets from several backend stores, such as git, s3 and [ORAS](https://oras.land/).


## Motivation & Use case

Sometimes you don't have a Key Management System (kms) to maintain your Keys.
Nevertheless ESO is a good choice to distribute the keys to Kubernetes in order to be ready for  future kms.

With [AGE](https://github.com/FiloSottile/age) & [Mozilla Sops](https://github.com/getsops/sops) you are able to maintain your secret files secure in git.

But how to provide them to ESO. This is where eso-sops-server come in to play.


The other backends are experiments, although I read in ESO issues that there is a unsatisfied need for such a s3 backed secrets as well.




## Architecture

![alt](images/architecture.drawio.png)

The solution is simple: sops and age are  installed as cli tool in the Container that runs the server. The server clones the configured git repos on startup locally, and decrypt a requested JSON file on demand.

The private (age) key of each user is configured on the server and mapped to the username. You don't have to provide them to the ESO.







## Installation

A simple helm chart for installation is provided in subfolder helm.

Config Map and Secrets has to provided beforehand.



## Configuration

Configuration can be done by environment variables pointing to FILES

### Environment variables

| Variable      | Content      |
| ------------- | ------------- |
| USERS_FILE | File containing permitted users |
| CONFIG_FILE | Main configuration file |
| GIT_CREDS_FILE | Filepath to the git credentials |
| AWS_CONFIG_FILE | Path to the AWS config file  |
| AWS_SHARED_CREDENTIALS_FILE | Path to the AWS credentials file  |
| ORAS_TOKEN_FILE | Path file containing OCI access token  |


### Files

You can find sample config files below as refrence                

#### Main config file (CONFIG_FILE)
```
# List of git repos containing secrets filesystem
repos:
   - name: sopstest
     url: https://github.com/hurzelpurzel/sopstest.git
     branch: "main"
     # refers to the git yaml profile to be used for login
     profile: default
# s3 buckets containing secrets filesystem
#buckets:
#  - name: sopstest
#    url: s3://my-secrets-bucket
#    region: us-east-1
#    profile: default
# OCI regristries containing secrets filesystem
#oci_registries:
#  - name: my-oci-repo
#    hostname: myregistry.example.com
#    repository: myproject/myrepo
#    image: myimage
#    tag: latest    
# other mounts containing secrets filesystem
#others:
#  - name: name     

# Mandatory base checkout dir      
checkout_dir: /workdir
```


#### User config file (USERS_FILE)

```
users:
  - name: admin
    password: admin
    age_key: "tbd"
    roles:
     - admin
     - user
  - name: other
    password: nop
    age_key: invalid
    roles:
     - invalid
```

#### GIT config (GIT_CREDS_FILE)

```
profiles:
  - name: "default"
    git_user: "githubuser"
    git_token: "pat"
```

# Usage

You can find a sample for a configuration auf an Webhook Secret Store in helm/eso-sample