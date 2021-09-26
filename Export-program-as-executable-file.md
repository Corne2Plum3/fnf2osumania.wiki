# Export program as executable file
We will use [PyInstaller](https://www.pyinstaller.org/) to export the program.
If you don't have this library, install using pip:
```
pip install pyinstaller
```

## Windows
1. Open the terminal where there are `main.py`. Then:
    ```
    pyinstaller -F -w main.py
    ```
2. In the generated folder `dist`, you will find `main.exe`: the executable file of the program. Rename it with the name of the program and **add the `config.json` file here**.
3. Then rename the folder dist with the name you want and export it as `.zip` file. Now the program can be exported and used by everyone.

## Linux
TO DO
