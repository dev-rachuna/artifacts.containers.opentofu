#!/usr/bin/env bash
set -euo pipefail

curl --proto '=https' --tlsv1.2 -fsSL https://get.opentofu.org/install-opentofu.sh -o /tmp/install-opentofu.sh
chmod +x /tmp/install-opentofu.sh
/tmp/install-opentofu.sh --install-method standalone
rm -fr /tmp/install-opentofu.sh
tofu --version

## terraform docs
curl -sLo /tmp/terraform-docs.tar.gz https://github.com/terraform-docs/terraform-docs/releases/download/v0.24.0/terraform-docs-v0.24.0-linux-amd64.tar.gz
tar -xzf /tmp/terraform-docs.tar.gz
chmod +x terraform-docs
mv terraform-docs /usr/local/bin/terraform-docs
rm -fr terraform-docs.tar.gz

terraform-docs -v

## terraform lint
curl -sLo /tmp/tflint_linux_amd64.zip https://github.com/terraform-linters/tflint/releases/download/v0.62.1/tflint_linux_amd64.zip
unzip /tmp/tflint_linux_amd64.zip
chmod +x tflint
mv tflint /usr/local/bin/tflint
rm -fr /tmp/tflint_linux_amd64.zip

tflint --version