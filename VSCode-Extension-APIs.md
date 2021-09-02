This file is an overview over all the Extension APIs of VSCode that are used.

# [Debugger Extension API](https://code.visualstudio.com/api/extension-guides/debugger-extension)
This is the main part that this extension provides. In extension.ts the debugger is registered and created. debugAdapter.ts launches venusDebug.ts which incorporates the Debug Adapter Protocoll. 

# [Command API](https://code.visualstudio.com/api/extension-guides/command)
A reasonable amount of functionality is exposed to commands. Commands are delcared in package.json and registered on extension activation in extension.ts

[Tree View](https://code.visualstudio.com/api/extension-guides/tree-view) 
We utilize the tree view api to show our custom menu in the debugger. See venusMenu.ts

# [Webview API](https://code.visualstudio.com/api/extension-guides/webview)
We utilize Webviews for most custom views. This includes ledmatrix, memoryui, robot, sevensegboard.

# [Virtual Documents](https://code.visualstudio.com/api/extension-guides/virtual-documents)
We use this api to create our assemblyView.ts

# [Text Decorator](https://github.com/microsoft/vscode-extension-samples/blob/main/decorator-sample/USAGE.md)
This is used to highlight the current line in the assembly view, see assemblyDecorator.ts

# [Task API](https://code.visualstudio.com/api/extension-guides/task-provider)
We use tasks to expose our automated build files. See [Development Wiki](https://github.com/hm-riscv/vscode-riscv-venus/wiki/Development).

# [VSCode Test API](https://code.visualstudio.com/api/working-with-extensions/testing-extension)
We implemented the test suite but dont use tests yet.

# [Pseudoterminal API](https://code.visualstudio.com/api/references/vscode-api#Pseudoterminal)
This API is used to create our venusTerminal.ts.
