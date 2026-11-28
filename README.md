# Retrieving-Machine
A machine that retrieves what had been stored or saved.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Retrieve that conversation for me, machine!" \
  | uvx retrieving-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install retrieving-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
retrieving-machine -a multilogue.txt
```
Or:
```bash
retrieving-machine multilogue.txt > response.txt
```
Or:
```bash
retrieving-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import retrieving_machine
```
