Install latest node.js:
```bash
curl -sL https://deb.nodesource.com/setup_13.x | sudo bash
sudo apt-get install -y nodejs
```  
Install yarn:
```bash
curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add - && \
     echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list && \
     apt-get update && apt-get install yarn
```
Install gems:
```bash
bundle install
```
Install node modules:
```bash
yarn install --check-files
```