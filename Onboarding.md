# Ingest Developer Getting Started

## Access

* [Git-Hub Organisation](https://github.com/HumanCellAtlas) (set up 2-factor auth; install secret on machine)
* [Slack: HCA](https://humancellatlas.slack.com/)
    * #ingest-devs-hinxton
    * #dcp
    * #dcp-ops
    * #dcp-security
    * #ebi-content-internal
    * #ebi-dev-team
* [Slack: AIT](https://embl-ebi-ait.slack.com)
* [All Spark](http://allspark.dev.data.humancellatlas.org/)
* [Quay.io](http://quay.io/)
* [Confluence](https://www.ebi.ac.uk/seqdb/confluence/display/HCA/Human+Cell+Atlas+Home)
* [Zenhub](https://app.zenhub.com/workspaces/dcp-5ac7bcf9465cb172b77760d9/)
* Google Apps (Google Drive [Shared HCA folder](https://drive.google.com/drive/folders/0B-_4IWxXwazQaEh1SnhOOHV4S0k) & Calendar) - use EBI Single sign-on

# Licenses
## JetBrains Licenses
* IntelliJ IDEA Ultimate
* PyCharm Professional
* WebStorm

1. Create a JetBrains Account using @ebi.ac.uk address
2. Email: [itsupport@ebi.ac.uk](mailto:itsupport@ebi.ac.uk)
3. Ask for to be included in the “JetBrains All Products Pack”

_Other software uses free/community licensing._

# Software
_Caveat: All practical descriptions for Mac/Linux._
1. [Homebrew](https://brew.sh/)
2. git and git-secrets
3. [Docker Desktop](https://www.docker.com/products/docker-desktop)
4. Kubernetes:
```
brew install kubernetes-cli
brew install docker-machine-driver-hyperkit
sudo chown root:wheel /usr/local/opt/docker-machine-driver-hyperkit/bin/docker-machine-driver-hyperkit
sudo chmod u+s /usr/local/opt/docker-machine-driver-hyperkit/bin/docker-machine-driver-hyperkit
```

## Repositories
### Ingest-Core (InteliJ)
#### Run Dependencies in Docker
```
docker-compose up mongo, rabbitmq
```
#### Run Locally
1. Add [Plugin](https://plugins.jetbrains.com/plugin/6317-lombok/) for [Project Lombok](https://projectlombok.org) 
2. Edit Preferences: Preferences | Build, Execution, Deployment | Build Tools | Gradle
    1. Build and run using: **Gradle**
    2. Run tests using: **IntelliJ IDEA**
3. [IntelliJ Configs](https://drive.google.com/open?id=10QiieJLj3WXylSIx6MOVyHTbnjB-lmpE)
    1. SCHEMA_BASE_URI=https://schema.humancellatlas.org/

### Ingest-Broker (PyCharm)
#### Run in Docker
```
docker build -t humancellatlas/ingest-broker .
docker-compose up
```
#### Run Locally
Install Python 3.6 or higher
```
brew install pyenv
pyenv install --list
pyenv install 3.7.4 
```
Will return something like:
```
Installed Python-3.7.4 to /Users/astaffer/.pyenv/versions/3.7.4
```
Preferences | Project: ingest-broker | Project Interpreter
[[/images/image1.png]]

### Ingest-UI
1. Install NVM
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
```
2. Add to ~/.bash_profile, Restart Terminal
```
source ~/.bashrc
```
3. Install Node
```
nvm install node
```
4. Install Yarn
```
brew install yarn
```
5. Add to ~/.bashrc, Restart Terminal
```
export PATH="$PATH:/usr/local/Cellar/yarn/1.17.3/bin"
```
6. Install global dependencies (ingest-ui/client):
```
npm install -g typescript@"<3.3.0"
npm install -g node-sass@4.12.0
npm install -g @angular/cli@"<8" @angular-devkit/build-angular@0.13.9 @angular/compiler-cli@"<8" @angular/compiler@"<8" @angular/core@"<8"
```
7. Install Local Packages (ingest-ui/client):
```
npm install
```
8. Install Local Packages (ingest-ui):
```
npm install
```

#### Ingest-Client
Preferences | Project: ingest-client | Project Interpreter
[[/images/image2.png]]
