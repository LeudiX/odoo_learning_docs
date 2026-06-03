# How to setup the Odoo virtual enviroment in Windows with VSCODE

- Open you Odoo workspace: mainly inside (odoo/server)
- Ctrl+Shift+P and select `Python: Create Interpreter` (follow the indications)
- Wait for the process to complete, if errors check your paths or consult it with the IA
- Update pip and install Odoo requirements.txt and the libraries u need to qork
- Ctrl+Shift+P and select `Python: Select Interpreter` (select the recommended one:.venv )
- Configure launch.json inside .vscode folder using the sample template (adjust the paths):

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "odoo-dev-19",
            "type": "debugpy",
            "request": "launch",
            "stopOnEntry": false,
            "python": "F:/Github/odoo 19 210426/server/.venv/Scripts/python.exe",
            //"python": "F:/Github/odoo 19 210426/python/python.exe",
            "program": "${workspaceFolder}/odoo-bin",
            "console": "integratedTerminal",
            "args": [
                "-c",
                "F:/Github/odoo 19 210426/server/odoo.conf",
                "--dev=reload",
                "--log-level=debug"
            ],
            "cwd": "${workspaceFolder}",
            "env": {},
            "justMyCode": true
        }
    ]
}
```

- Try running the server, if errors on code, helpers are showed u must solve them (Odoo 17 intermediate versions
gave me some conflict with .venv when running the server)
- Enjoy !!!
