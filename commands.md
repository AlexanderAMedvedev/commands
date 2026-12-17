# PREPARE GIT
git config user.name "AlexMed"
git config user.email "workEmail@company.com"

# PREPARE .ENV FOR PYTHON PROJECT AND RUN THE PROJECT FROM COMMAND LINE
## macOS
python3 -m venv .venv
source .venv/bin/activate

python3 calibrate_camera.py

## Windows
python3 -m venv .venv
Set-ExecutionPolicy -Scope CurrentUser
  `type the answer:` RemoteSigned
.venv\Scripts\Activate.ps1

.venv\Scripts\python.exe calibrate_camera.py

# INSTALL DEPENDENCIES FROM THE *.toml - FILE FOR THE PROJECT
pip install git+https://github.com/AlexanderAMedvedev/SOME_DEPENDENCY.git@SOME_TAG

pip install opencv-python

pip install .
pip uninstall -y <your-project>

pip install uv
uv sync --all-groups

`to also install the dependencies from toml-file from [project.optional-dependencies] -> dev subsection`
pip install -e ".[dev]"

# CHANGE THE PARTICULAR GIT DEPENDENCY
`change the tag in toml-file and command:`
uv sync

`replace the downloaded Git version of <some_package like cv_shared> in your virtual environment with a live link to your local <some_package like cv_shared> folder, without reinstalling or downgrading any other packages:`
uv pip install --no-deps -e ../../cv_shared

`if the dependency does not have tag (update uv.lock and immediately apply the change to virtual environment):`
uv sync --upgrade-package <package-name>

# INSTALL NEW DEPENDENCY
uv add <package-name>

# UNINSTALL DEPENDENCY
uv remove <package-name>

# CHECK PYTHON INTERPRETER (VS CODE)
`Windows` Ctrl + Shift + P 
`Mac`      Cmd + Shift + P
`write:` Python: Select Interpreter
choose the proper environment 

# RUN PYTHON TESTS
`just for one file`
pytest some_file.py

`more detailed output`
pytest -v some_file.py

# UPPERCASE/LOWERCASE THE TEXT
1. Windows: Ctrl + Shift + P (macOS: Cmd + Shift + P)
2. Type 'Transform to Uppercase/Lowercase'
