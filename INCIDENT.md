\## Fault 1: Wrong status code in linkwatch.py when device is down

Symptom: Returned status code 500 when a device failed instead of returning status code 503

Cause: Misconfiguration in linkwatch.py file, the file is configured to return 500 in status\_code when it should've been configured with return 503

Fix:

In linkwatch.py, under def status\_code(summary):

change: if summary\["down"]:

&#x20;       return 500

to:   if summary\["down"]:

&#x20;       return 503

Prevent: Run the test on every push or pull

\------------------------------------------------------------------------------------------------------------



\## Fault 2: Server did not only accepted a local host

Symptom: The server only accepted the host 127.0.0.1 and not everyone

Cause: Misconfiguration in server.py, 127.0.0.1 is the standard IPv4 loopback address so the server only accepted the connection from the localhost

Fix:

In server.py, near the top of the file:

change: HOST = "127.0.0.1"

to: HOST = "0.0.0.0"

Prevent: Run the test on every push or pull

\------------------------------------------------------------------------------------------------------------



\## Fault 3: Incorrect return in /health

Symptom: The config returned "up" instead of "ok" like the test wanted

Cause: Misconfiguration in server.py file, under def handle, if path == /health; the config return "up"

Fix:

change: return 200, json.dumps({"status": "up", "seed": linkwatch.SEED})

to: return 200, json.dumps({"status": "ok", "seed": linkwatch.SEED})

Prevent: Make a set rule for the return code so that the team don't write code that don't work with each other

\-----------------------------------------------------------------------------------------------------------



\## Fault 4: Compose pointing to a non-existing folder

Symptom: compose.yaml set the build context to the app folder that does not exist so docker compose build would fail

Cause: The build context in the file pointed to a folder that does not exist

Fix: Change "context: ./app" to "context: ."

Prevent: Check where the dockerfile is before writing the compose file

\----------------------------------------------------------------------------------------------------------



\## Fault 5: links.log not copied into the docker image

Symptom: The COPY line in the file only copied 2 files: linkwatch and server but in compose.yaml the data file point to /app/data/links.logs

Cause: Missing the second COPY line to copy the links.log file into the image

Fix: Add the line "COPY data/ ./data/" under the first COPY line

Prevent: Start the image build and request a summary, if the response is an error then the missing file is caught

\------------------------------------------------------------------------------------------------------------



\## Fault 6: In ci.yml, matrix.python-version is defined but matrix.python is not define

Symptom: In the ci.yml file, strategy -> matrix defined "matrix.python-version" but later the code calls for "matrix.python", missing the -version

Cause: Missing the -version in the "with" block

Fix:

change  with:

&#x20;         python-version: ${{ matrix.python }}

to	  with:

&#x20;         python-version: ${{ matrix.python-version }}

Prevent: Add a step like python --version to check the version of python it has

\----------------------------------------------------------------------------------------------------------



\## Fault 7: Jenkinsfile has no agent to run

Symptom: Jenkinsfile has "agent none" at the top of the file so the install, test and build image stages does not have an agent which would cause it to fail

Cause: "agent none" was configure in the Jenkinsfile

Fix: change "agent none" to "agent any"

Prevent: Run the pipeline in a test before merging, this would fail if it was ran so the team would know something was wrong

\------------------------------------------------------------------------------------------------------------



\## Fault 8: cache\_valid\_time cannot be text

Symptom: In site.yml, in the Install Python task, cache\_valid\_time is listed as "one hour" but the apt module expected a number of seconds

Cause: The apt module is expecting the cache\_valid\_time to have a number of seconds value but the file listed it as "one hour" which is a text and not a number

Fix: Change "one hour" to 3600, 3600 is one hour but in seconds

Prevent: Run the playbook in a test container, if a task fail then it is caught before deploying



