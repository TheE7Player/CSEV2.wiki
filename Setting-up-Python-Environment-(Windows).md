## Windows ~ Environment Setup
> You can copy the `\env` folder from the `Release`, but if you want to add any modifications - you might as well do it manually.
***
# Step 1: Python

Ensure you have `Python 3.7+` installed first and ensure that the `PATH` is set in your `WINDOWS ENVIRONMENT PATHS` so you can use `CMD` with `Python` command.

Open up your `Command Prompt` to the directory of the application where the `main.py` is located.
> You can open the folder in `Explorer` and then replace the path with `cmd` to automatically open `cmd` to that `direct path`

Assuming your have your python path already, enter the following command: 
> Use 'Python3' if 'Python' command is not working (If not, check that your `PATH` is set correctly!)

```
python/python3 -m venv env
```
where:
* `-m` : Tells python to target a module
* `venv` : Tells python to create a new `Virtual Environment`
* `env` : The name of the `venv` we are going to create (Project used name `env` - won't work if its something else!)

***
# Step 2: Activating the Virtual Environment
Once you have your `venv` setup as `env`, wait for it to process completely before doing any further actions.

Now we need to install the `dependencies` required to run the script. We have to activate the environment `.bat` now to do so.

Now navigate inside the `\env` folder you created, follow onto the current directories : `\env\Scripts`

To do this from the root folder, you can do the following command in `CMD`:

```
cd env\Scripts
```

This means we have now navigated from `<root>` to `<root>\env\Scripts\` where the `activate.bat` is located.

Once your in that path, you can just simply call `activate` or `activate.bat` to start the `virtual environment`

Your `Command Prompt` should have the `venv` name as its prefix surrounded by brackets to show that it is active.

So, it should display the following:
```
(env) <root>\env\Scripts>
```

**Great!** We are now in our own environment, now we need to get the needed packages!
***
# Step 3: Installing the Packages
Lets use the `requirements.txt` to do so automatically for us.

> Make sure the prefix is still displaying - we can leave the `venv` by typing `deactivate`

So put in the following command to start the process:
> Note: You may need to use `absolute pathing` instead of `relative pathing` stated here, this means you need to use the `full path` of where the `.txt` is located

```
pip install -r requirements.txt
```

Wait for that to finish, then we can `deactive` our `venv` as we've hit the end of it - unless you wish to run it - keep it open.
***
# Step 4: Running the script

**Fantastic**! You create a new `virtual environment` and now are ready to use or develop further the application. Make sure you have the environment setup - so you better run that `activate.bat` from later on if you didn't already!

After activating the environment - the `(env)` prefix - you can run it normally with the following command using `full pathing`:

> Note: Change the `<root>` to the path where the `main.py` is located

```
python <root>\main.py
```

If your calling/executing the program out-with the `virtual environment`, you need to target the `python.exe` instead...
```
<root>\env\Scripts\python.exe <root>\main.py
```

Well done. Pat yourself in the back, you did more than most people think! :3
***