# github-actions-set-secrets


#!/bin/bash

REPO="Repo-Name"

gh secret set DEVELOP_SSH_SECRET --repo $REPO --body "$(cat id_rsa)"
gh secret set DOCKER_REGISTRY_TOKEN --repo $REPO --body "MI-SUPER-TOKEN"

gh variable set DEVELOP_SSH_HOST --repo $REPO --body "MI-SUPER-IP"
gh variable set DEVELOP_SSH_USERNAME --repo $REPO --body "MI-SUPER-SSH-USER"
gh variable set DOCKER_REGISTRY_USER --repo $REPO --body "MI-SUPER-REGISTRY-USER"
