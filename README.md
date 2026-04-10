# github-actions-set-secrets


#!/bin/bash

REPO="Repo-Name"

# -------- DEVELOP --------
gh secret set SSH_PRIVATE_KEY --repo $REPO --env develop --body "$(cat id_rsa_dev)"
gh secret set DOCKER_TOKEN --repo $REPO --env develop --body "TOKEN_DEV"

gh variable set SSH_HOST --repo $REPO --env develop --body "IP_DEV"
gh variable set SSH_USER --repo $REPO --env develop --body "USER_DEV"

# -------- STAGING --------
gh secret set SSH_PRIVATE_KEY --repo $REPO --env staging --body "$(cat id_rsa_staging)"
gh secret set DOCKER_TOKEN --repo $REPO --env staging --body "TOKEN_STAGING"

gh variable set SSH_HOST --repo $REPO --env staging --body "IP_STAGING"
gh variable set SSH_USER --repo $REPO --env staging --body "USER_STAGING"

# -------- PRODUCTION --------
gh secret set SSH_PRIVATE_KEY --repo $REPO --env production --body "$(cat id_rsa_prod)"
gh secret set DOCKER_TOKEN --repo $REPO --env production --body "TOKEN_PROD"

gh variable set SSH_HOST --repo $REPO --env production --body "IP_PROD"
gh variable set SSH_USER --repo $REPO --env production --body "USER_PROD"
