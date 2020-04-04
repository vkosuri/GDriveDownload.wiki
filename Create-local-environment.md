``` Bash
# Update repository information
sudo apt-get update

# Install git package
sudo apt-get install git

# Configure git
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

# If you don't have virtual environment in you machine please do install with necessary packages
sudo apt-get install build-essential libssl-dev libffi-dev python-dev
sudo apt-get install virtualenv

# create a virtual environment
virtualenv -p python3 venv

# activate virtual environment
source venv/bin/activate

# Clone and Install requirements of this package
pip install -r requirements.txt
```
