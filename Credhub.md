Here its a code that will generate credhubs or update them as needed:

```python
import os
from datetime import datetime
import json
import sys

def read_nested_objects(data, prefix="", props=None):
    """
    Recursively reads a dictionary with nested objects and returns a flattened dictionary
    of key-value pairs.

    :param data: The dictionary to read.
    :param prefix: An optional prefix string to add to all keys.
    :param props: An optional dictionary to store the resulting key-value pairs.
    :return: A flattened dictionary of key-value pairs.
    """
    if props is None:
        props = {}

    for key, value in data.items():
        if isinstance(value, dict):
            read_nested_objects(value, f"{prefix}{key}.", props)
        else:
            props[f"{prefix}{key}"] = value

    return props


country = input("Enter country: ")
service_name = input("Enter service name: ")
credhub_name = input("Enter credhub name: ")
env_credhub_name = input("Enter Env name: ")


# Accept multiline input for value field
print("Enter value (press Enter twice to finish):")
value_lines = []
while True:
    line = input()
    if not line:
        break
    value_lines.append(line)

# Convert multiline input into single line
value = ' '.join(value_lines)

description = input("Enter description: ")
change_request_info = input("Enter change request info: ")
type_ = input("Enter type: ") or "Credhub"

file_name = country+"_"+credhub_name+"_"+env_credhub_name+".json"
updated_date = datetime.now()

# Find the directory where the file exists, if any
file_dir = None
for root, dirs, files in os.walk('.'):
    if file_name in files:
        file_dir = root
        break

latest_version = None

if file_dir is not None:
    # Change the current working directory to the file directory
    os.chdir(file_dir)

    myfileContent = open(file_name, "r").read()
    dict1 = read_nested_objects(json.loads(myfileContent))
    dict2 = read_nested_objects(json.loads(value))

    # Find keys that are different between the dictionaries
    keys_diff = set(dict1.keys()) ^ set(dict2.keys())

    # Find keys that have different values between the dictionaries
    vals_diff = set(k for k in dict1 if k in dict2 and dict1[k] != dict2[k])

    # Combine the key and value differences into a single dictionary
    diff = {k: (dict1.get(k, None), dict2.get(k, None)) for k in keys_diff.union(vals_diff)}
    print(diff)
    is_correct = input("\n Is the difference correct: \n ");

    if is_correct == "false":
        sys.exit()

    # Get the latest version number
    existing_versions = [f for f in os.listdir() if f.startswith(file_name + '_') and not os.path.isdir(f)]
    latest_version = max([int(v.split('_')[-1]) for v in existing_versions]) if existing_versions else 0

    # Rename the existing file with increased version number
    os.rename(file_name, file_name + '_' + str(latest_version + 1))
else:
    os.chdir(service_name)

# Create the new file with given name and content
with open(file_name, 'w') as f:
    f.write(value)

# Change back to the original working directory
os.chdir('..')

myfile = open("change_history.csv", "a")
if latest_version is None:
    latest_version = 0

myfile.write(', '.join([country, service_name, credhub_name, env_credhub_name, description, type_, str(latest_version+1), str(datetime.now())]))
myfile.write("\n")

```

To read the credhub:

```python
import os

def list_files(startpath):
    """
    This function takes a directory path as input and recursively lists all the files
    and directories inside it.
    """
    for root, dirs, files in os.walk(startpath):
        for filename in files:
            print(os.path.join(root, filename))

# Call the function with the current directory path
list_files('.')

def print_file_content(file_name):
    file_dir = None
    for root, dirs, files in os.walk('.'):
        if file_name in files:
            file_dir = root
            break
    if(file_dir is None):
        return None

    myfile = open(file_dir+"/"+file_name, "r")
    return myfile.read()

filename = input("Filename:: ")

fileContent = print_file_content(filename)

if(fileContent is None):
    answer = input("Unable to find file, do you want me to walk you through the steps to find the file? (y/n): ")
    if(answer == "y"):
        country = input("Enter country: ")
        credhub_name = input("Enter credhub name: ")
        env_credhub_name = input("Enter Env name: ")
        file_name = country+"_"+credhub_name+"_"+env_credhub_name+".json"
        print_file_content(file_name)
    else:
        print("Noted, exiting the program")
```

You will have to create a file name "change_history.csv" in the root directory where the python scripts are added::

```
country, service_name, credhub_name, env, description, type, version, updatedAt
```

[logstash-offline-plugins-7.17.7.zip](https://github.com/shah-smit/observability-spring-demo/files/11093003/logstash-offline-plugins-7.17.7.zip)

Install::
```
bin/logstash-plugin install file:///Users/Smit/Desktop/logstash-7.17.7/logstash-offline-plugins-7.17.7.zip
```

Update::
```
bin/logstash-plugin update logstash-integration-kafka 
```
