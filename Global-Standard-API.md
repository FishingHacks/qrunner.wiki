# Functions

[open](#open) | [notify](#notify) | [clipboard.copy](#clipboardcopy) | [clipboard.paste](#clipboardpaste) | [fs.copy](#fscopy) | [fs.move](#fsmove) | [fs.link](#fslink) | [fs.listDir](#fslistDir) | [fs.removeFile](#fsremoveFile) | [fs.removeDir](#fsremoveDir) | [fs.delete](#fsdelete) | [fs.createDir](#fscreateDir) | [fs.isFile](#fsisFile) | [fs.isDir](#fsisDir) | [fs.ensureDir](#fsensureDir) | [fs.ensureFile](#fsensureFile) | [fs.tree](#fstree) | [fs.findFiles](#fsfindFiles) | [fs.getCwd](#fsgetCwd) | [fs.copySync](#fscopySync) | [fs.moveSync](#fsmoveSync) | [fs.linkSync](#fslinkSync) | [fs.listDirSync](#fslistDirSync) | [fs.removeFileSync](#fsremoveFileSync) | [fs.removeDirSync](#fsremoveDirSync) | [fs.deleteSync](#fsdeleteSync) | [fs.createDirSync](#fscreateDirSync) | [fs.isFileSync](#fsisFileSync) | [fs.isDirSync](#fsisDirSync) | [fs.ensureDirSync](#fsensureDirSync) | [fs.ensureFileSync](#fsensureFileSync) | [fs.treeSync](#fstreeSync) | [fs.findFilesSync](#fsfindFilesSync) | [npm](#npm) | [getPackageManager](#getPackageManager) | [env](#env) | [timeToMs](#timeToMs) | [sleep](#sleep) | [sleepSync](#sleepSync) | [getEnvFile](#getEnvFile) | [getHomePath](#getHomePath) | [logToFile](#logToFile) | [logToFileSync](#logToFileSync) | [clearAllIntervals](#clearAllIntervals) | [clearAllTimeouts](#clearAllTimeouts) | [isWin](#isWin) | [isMac](#isMac) | [isLinux](#isLinux) | [md](#md) | [send](#send) | [sendWithResponse](#sendWithResponse) | [cd](#cd) | [getLogDir](#getLogDir) | [getLogFile](#getLogFile) | [getPackageDir](#getPackageDir) | [arg](#arg) | [hide](#hide) | [show](#show) | [spawn](#spawn) | [highlight](#highlight) | [getHljsStyle](#getHljsStyle) | [widget](#widget) | [dev](#dev) | [updateWidget](#updateWidget) | [get](#get) | [db](#db) | [loader](#loader) | [setTabs](#setTabs) | [removeTabs](#removeTabs) | [onTab](#onTab) | [div](#div) | [resetDiv](#resetDiv) | [setTab](#setTab) | [drop](#drop) | [edit](#edit) | [onEvent](#onEvent) | [closeWidget](#closeWidget) | [startDrag](#startDrag) | [textarea](#textarea) | [tmp](#tmp) | [API Namespace](#API-Namespace)

---

## open
[back to the top](#)

**Typedefinition**
```typescript
function open(path: string): Promise<void>;
```

> Open opens a file or url based on the desktops default behavior.
>
> Strongly recommended if you are working with files
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { sep } from 'path';

const images = await fs.findFiles(getHomePath(), {
    extensions: ['png', 'jpg', 'jpeg'],
});
const path = await arg(
    'Select file',
    images.map((el) => ({
        name: el.split(sep).pop(),
        description: el,
        key: el,
    }))
);
open(path);
```

---

## notify
[back to the top](#)

**Typedefinition**
```typescript
function notify(title: string, body?: string): void;
```

> Notify send a notification to the user. If no body is present, notify uses only the title, or uses the title as the body, based on the notification system requirement.
>
> **Support**: Linux

**Example**

```typescript
notify('test-script.ts', 'You ran the test script!');
```

---

## clipboard.copy
[back to the top](#)

**Typedefinition**
```typescript
function copy(value: string): Promise<void>;
```

> Copies text to the user's clipboard
>
> **Supports**: Linux Windows MacOs

**Example**

```typescript
const credential = '<some-credential>';
clipboard.copy(credential);
```

---

## clipboard.paste
[back to the top](#)

**Typedefinition**
```typescript
function paste(): Promise<void>;
```

> Simulates Ctrl+V and pastes the top value of the clipboard
>
> **Supports**:

**Example**

```typescript
clipboard.paste('Test text');
```

---

## fs.copy
[back to the top](#)

**Typedefinition**
```typescript
function copy(from: string, to: string): Promise<void>;
```

> Copy a file
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const from = await arg('Copy from:');
fs.copy(from, await arg('Copy from ' + from + ' To:'));
```

---

## fs.move
[back to the top](#)

**Typedefinition**
```typescript
function move(from: string, to: string): Promise<void>;
```

> Move a file
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const from = await arg('Move from:');
fs.move(from, await arg('Move from ' + from + ' To:'));
```

---

## fs.link
[back to the top](#)

**Typedefinition**
```typescript
function link(from: string, to: string): Promise<void>;
```

> Create a symbolic link
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const from = await arg('Link from:');
fs.link(from, await arg('Link from ' + from + ' To:'));
```

---

## fs.listDir
[back to the top](#)

**Typedefinition**
```typescript
function listDir(dir: string): Promise<string[]>;
```

> List the contents of a specified Directory
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const entries = await fs.listDir('/bin');
$(await arg('Select application', entries));
```

---

## fs.removeFile
[back to the top](#)

**Typedefinition**
```typescript
function removeFile(path: string): Promise<void>;
```

> Remove a File
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.removeFile(join(getHomePath(), '.qrunner/logs/console.log'));
```

---

## fs.removeDir
[back to the top](#)

**Typedefinition**
```typescript
function removeDir(path: string): Promise<void>;
```

> Remove a Folder
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.removeDir(join(getHomePath(), '.qrunner'));
```

---

## fs.delete
[back to the top](#)

**Typedefinition**
```typescript
function delete(path: string): Promise<void>;
```

> Remove a File or Folder
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.delete(join(getHomePath(), '.qrunner'));
```

---

## fs.createDir
[back to the top](#)

**Typedefinition**
```typescript
function createDir(path: string): Promise<void>;
```

> Create a Folder
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.createDir(join(getHomePath(), '.qrunner/tmp'));
```

---

## fs.isFile
[back to the top](#)

**Typedefinition**
```typescript
function isFile(path: string): Promise<boolean>;
```

> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
if (!(await fs.isFile(join(getHomePath(), '.qrunner/logs/console.log'))))
    throw new Error('No logs/console.log found');
```

---

## fs.isDir
[back to the top](#)

**Typedefinition**
```typescript
function isDir(path: string): Promise<boolean>;
```

> Check if a path points to an Directory
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
if (!(await fs.isDir(join(getHomePath(), '.qrunner'))))
    throw new Error('This should never happen');
```

---

## fs.ensureDir
[back to the top](#)

**Typedefinition**
```typescript
function ensureDir(path: string): Promise<void>;
```

> Ensure the existence of an directory synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.ensureDir(join(getHomePath(), '.qrunner'));
```

---

## fs.ensureFile
[back to the top](#)

**Typedefinition**
```typescript
function ensureFile(path: string, contents: string): Promise<void>;
```

> Ensure the existence of an file synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.ensureFile(join(getHomePath(), '.qrunner/logs/console.log'), '');
```

---

## fs.tree
[back to the top](#)

**Typedefinition**
```typescript
function tree(path: string): Promise<string[]>;
```

> Create a tree of a folder synchronously. Files are specified in absolute paths
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { sep } from 'path';
const files = await fs.tree(getHomePath());
const file = await arg(
    'Choose file',
    files.map((el) => ({ key: el, name: el.split(sep).pop(), description: el }))
);
open(file);
```

---

## fs.findFiles
[back to the top](#)

**Typedefinition**
```typescript
interface FileFinderOptions {
    extensions?: string[];
    extension?: string;
    filenames?: string[];
    filename?: string;
    validate?(
        filename: string,
        extension: string,
        fileWithExtension: string,
        absolutePath: string
    ): boolean;
}
function findFiles(path: string, options: FileFinderOptions): Promise<string[]>;
```

> Find a file in a directory synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { sep } from 'path';
const files = await fs.findFiles(getHomePath(), {
    extensions: ['png', 'jpeg', 'jpg'],
});
const file = await arg(
    'Choose Picture',
    files.map((el) => ({ key: el, name: el.split(sep).pop(), description: el }))
);
open(file);
```

---

## fs.getCwd
[back to the top](#)

**Typedefinition**
```typescript
function getCwd(): string;
```

> Get the current working directory
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
notify('cwd', fs.getCwd());
```

---

## fs.copySync
[back to the top](#)

**Typedefinition**
```typescript
function copySync(from: string, to: string): void;
```

> Copy a file synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const from = await arg('Copy from:');
fs.copySync(from, await arg('Copy from ' + from + ' To:'));
```

---

## fs.moveSync
[back to the top](#)

**Typedefinition**
```typescript
function moveSync(from: string, to: string): void;
```

> Move a file synchronously
>
> **Supports**: Linux Windows MacOS

```typescript
const from = await arg('Move from:');
fs.moveSync(from, await arg('Move from ' + from + ' To:'));
```

---

## fs.linkSync
[back to the top](#)

**Typedefinition**
```typescript
function linkSync(from: string, to: string): void;
```

> Create a Symbolic Link synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const from = await arg('Link from:');
fs.linkSync(from, await arg('Link from ' + from + ' To:'));
```

---

## fs.listDirSync
[back to the top](#)

**Typedefinition**
```typescript
function listDirSync(dir: string): string[];
```

> List a Directory synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const entries = fs.listDirSync('/bin');
$(await arg('Select application', entries));
```

---

## fs.removeFileSync
[back to the top](#)

**Typedefinition**
```typescript
function removeFileSync(path: string): void;
```

> Delete a File synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.removeFileSync(join(getHomePath(), '.qrunner/logs/console.log'));
```

---

## fs.removeDirSync
[back to the top](#)

**Typedefinition**
```typescript
function removeDirSync(path: string): void;
```

> Remove a Folder synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.removeDirSync(join(getHomePath(), '.qrunner'));
```

---

## fs.deleteSync
[back to the top](#)

**Typedefinition**
```typescript
function deleteSync(path: string): void;
```

> Remove a File or Folder synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.deleteSync(join(getHomePath(), '.qrunner'));
```

---

## fs.createDirSync
[back to the top](#)

**Typedefinition**
```typescript
function createDirSync(path: string): void;
```

> Create a Directory synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.createDirSync(join(getHomePath(), '.qrunner/tmp'));
```

---

## fs.isFileSync
[back to the top](#)

**Typedefinition**
```typescript
function isFileSync(path: string): boolean;
```

> Check if a path points to a file synchronously
>
> **Supports**: Linux Windows MacOS
> **Example**

```typescript
import { join } from 'path';
if (!fs.isFileSync(join(getHomePath(), '.qrunner/logs/console.log')))
    throw new Error('No logs/console.log found');
```

---

## fs.isDirSync
[back to the top](#)

**Typedefinition**
```typescript
function isDirSync(path: string): boolean;
```

> Check if a path points to a folder synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
if (!fs.isDirSync(join(getHomePath(), '.qrunner')))
    throw new Error('This should never happen');
```

---

## fs.ensureDirSync
[back to the top](#)

**Typedefinition**
```typescript
function ensureDirSync(path: string): void;
```

> Ensure the existence of an directory synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.ensureDirSync(join(getHomePath(), '.qrunner'));
```

---

## fs.ensureFileSync
[back to the top](#)

**Typedefinition**
```typescript
function ensureFileSync(path: string, contents: string): void;
```

> Ensure the existence of an file synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
fs.ensureFileSync(join(getHomePath(), '.qrunner/logs/console.log'), '');
```

---

## fs.treeSync
[back to the top](#)

**Typedefinition**
```typescript
function treeSync(path: string): string[];
```

> Create a tree of a folder synchronously. Files are specified in absolute paths
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { sep } from 'path';
const files = fs.treeSync(getHomePath());
const file = await arg(
    'Choose file',
    files.map((el) => ({ key: el, name: el.split(sep).pop(), description: el }))
);
open(file);
```

---

## fs.findFilesSync
[back to the top](#)

**Typedefinition**
```typescript
interface FileFinderOptions {
    extensions?: string[];
    extension?: string;
    filenames?: string[];
    filename?: string;
    validate?(
        filename: string,
        extension: string,
        fileWithExtension: string,
        absolutePath: string
    ): boolean;
}
function findFilesSync(path: string, options: FileFinderOptions): string[];
```

> Find a file in a directory synchronously
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { sep } from 'path';
const files = fs.findFilesSync(getHomePath(), {
    extensions: ['png', 'jpeg', 'jpg'],
});
const file = await arg(
    'Choose Picture',
    files.map((el) => ({ key: el, name: el.split(sep).pop(), description: el }))
);
open(file);
```

---

## $

**Typedefinition**
```typescript
interface Process {
    stdout: Buffer;
    stderr: Buffer;
    statusCode: number;
    errored: boolean;
}
function $(command: string): Promise<Process>;
```

> Run a command like you do in a shell
>
> **Warn**
>
> You will have to escape all arguments, as this practically just runs the `command` in a shell
>
> **Supports** Linux Windows MacOS

**Example**

```typescript
const program = await arg('Check for program with name:');
const proc = await $(program + ' -v');
if (proc.statusCode !== 0 || proc.errored)
    notify('Program checker', program + ' is not installed!');
else notify('Program checker', program + ' is installed!');
```

---

## npm
[back to the top](#)

**Typedefinition**
```typescript
function npm(package: string): Promise<any>;
```

> Import a NPM Module, and download it first, if needed
>
> **Tip**: For typing, use

```typescript
const module: typeof import('<module-name>') = await npm('<module-name>');

// Example:
const { highlight }: typeof import('highlight.js') = await npm('highlight.js');
```

> **Supports**: Linux Windows MacOS

**Example**

```typescript
const { faker } = await npm('@faker-js/faker');
clipboard.copy(faker.name.firstName());
```

---

## getPackageManager
[back to the top](#)

**Typedefinition**
```typescript
function getPackageManager(): 'npm' | 'pnpm' | 'yarn';
```

> Get the currently installed package manager. It will prefer pnpm over yarn over npm. If none is installed, it will throw an Error. This should never happen, as an installed package manager is a requirement for the scripts to run
>
> **Supports**: Linux MacOS Windows

**Example**

```typescript
notify('Package manager', 'You have ' + getPackageManager() + ' installed!');
```

---

## env
[back to the top](#)

**Typedefinition**
```typescript
function env(key: string): Promise<string>;
```

> Retrieve an environment variable. If not present, it will ask the user to input the value. The environment is in `$HOME/.ts-runner/env.json`
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const secret = await env('some_secret');

console.log('Secret: ' + secret);
```

---

## timeToMs
[back to the top](#)

**Typedefinition**
```typescript
interface TimeConfig {
    milliseconds?: number;
    seconds?: number;
    minutes?: number;
    hours?: number;
    days?: number;
}
function timeToMs(time: TimeConfig): number;
```

> Convert the specified time into milliseconds
>
> **Supports** Linux Windows MacOS

**Example**

```typescript
console.log(
    '10 days, 5 hours, 2.5 minutes, 1.25 seconds and 1.125 milliseconds in milliseconds is',
    timeToMs({
        milliseconds: 1.125,
        seconds: 1.25,
        minutes: 2.5,
        hours: 5,
        days: 10,
    })
);
```

---

## sleep
[back to the top](#)

**Typedefinition**
```typescript
function sleep(time: TimeConfig): Promise<void>;
```

> Return a promise that resolves in the specified time
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
for (let i = 10; i > 0; --i) {
    console.log(i);
    await sleep({ seconds: 1 });
}
console.log('after 10s cooldown');
```

---

## sleepSync
[back to the top](#)

**Typedefinition**
```typescript
function sleepSync(time: TimeConfig): void;
```

> Halts execution for the specified amount of time. Not recommended
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
for (let i = 10; i > 0; --i) {
    console.log(i);
    sleepSync({ seconds: 1 });
}
console.log('after 10s cooldown');
```

---

## getEnvFile
[back to the top](#)

**Typedefinition**
```typescript
function getEnvFile(): string;
```

> Get's the location of the file that holds all environment variables. File is of type `application/json`.
>
> **Supports** Linux Windows MacOS

**Example**

```typescript
import { writeFileSync } from 'fs';
function resetEnv() {
    writeFileSync(getEnvFile(), '{}');
}
```

---

## getHomePath
[back to the top](#)

**Typedefinition**
```typescript
function getHomePath(): string;
```

> Returns the user's home folder path
>
> **Supports** Linux Windows MacOS

```typescript
console.log('Home path:', getHomePath());
```

---

## logToFile
[back to the top](#)

**Typedefinition**
```typescript
function logToFile(
    level: 'warn' | 'error' | 'info',
    message: string,
    ...args: any[]
): Promise<void>;
```

> Logs a message with the level to the logfile. Works like console.log / util.format
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
logToFile('info', 'Test %s!', 'info log');
```

---

## logToFileSync
[back to the top](#)

**Typedefinition**
```typescript
function logToFileSync(
    level: 'warn' | 'error' | 'info',
    message: string,
    ...args: any[]
): void;
```

> Logs a message with the level to the logfile synchronously. Works like console.log / util.format
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
logToFileSync('info', 'Test %s!', 'info log');
```

---

## clearAllIntervals
[back to the top](#)

**Typedefinition**
```typescript
function clearAllIntervals(): void;
```

> Clears all Intervals
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
setInterval(() => console.log('a'), 1000);
setTimeout(clearAllIntervals, 10000);
```

---

## clearAllTimeouts
[back to the top](#)

**Typedefinition**
```typescript
function clearAllTimeouts(): void;
```

> Clears all Timeouts
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
setTimeout(() => console.log('this should never happen'), 1000);
clearAllTimeout();
```

---

## isWin
[back to the top](#)

**Typedefinition**
```typescript
function isWin(): boolean;
```

> Returns if you are on Windows
>
> **Supports**: Everything

**Example**

```typescript
if (isWin()) console.log('Env is windows');
else console.log('Env is not windows');
```

---

## isMac
[back to the top](#)

**Typedefinition**
```typescript
function isMac(): boolean;
```

> Returns if you are on MacOS
>
> **Supports**: Everything

**Example**

```typescript
if (isMac()) console.log('Env is MacOS');
else console.log('Env is not MacOS');
```

---

## isLinux
[back to the top](#)

**Typedefinition**
```typescript
function isLinux(): boolean;
```

> Returns if you are on Linux
>
> **Supports**: Everything

**Example**

```typescript
if (isLinux()) console.log('Env is Linux');
else console.log('Env is not Linux');
```

---

## md
[back to the top](#)

**Typedefinition**
```typescript
function md(text: string): string;
```

> Converts Markdown to HTML
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
let text = '';

for (let i = 0; i < 6; ++i) text += '#'.repeat(i + 1) + ' h' + (i + 1) + '\n\n;

div(md(text));
```

---

## send
[back to the top](#)

```typescript
declare enum Channel {
    OPEN = 0,
    COPY = 1,
    PASTE = 2,
    GET_ENV = 3,
    WRITE = 4,
    ARG = 5,
    HIDE = 6,
    SHOW = 7,
    ERROR = 8,
    SHOW_WIDGET = 9,
    OPEN_DEVTOOLS = 10,
    UPDATE_WIDGET = 11,
    UPDATE_ERROR_LOADER = 12,
    SET_TAB_DATA = 13,
    ON_TAB = 14,
    SET_DIV_DATA = 15,
    SWITCH_TAB = 16,
    GET_PREVIEW = 17,
    SET_PREVIEW = 18,
    DROP = 19,
    ON_EVENT = 20,
    CLOSE_WIDGET = 21,
}
declare function send(channel: Channel, data: any): Promise<void>;
```

> Send a message to a channel using IPC.
>
> **Note**: This is mainly used for APIs, not recommended, as you can usually do everything in a destinct function (for example, the `OPEN` channel is used under the hood by `open(...)`)
>
> **Supports**: Everything

**Example**

```typescript
send(Channel.OPEN, { path: await arg('path') });
```

---

## sendWithResponse
[back to the top](#)

**Typedefinition**
```typescript
function sendWithResponse(channel: Channel, data: any): Promise<any>;
```

> Sends a message to a channel usinc IPC and waits for a response.
>
> **Note**: This is mainly used for APIs, not recommended, as you can usually do everything in a destinct function (for example, the `SHOW_WIDGET` channel is used under the hood by `widget(...)`)
>
> **Supports**: Everything

**Example**

```typescript
const secret = await sendWithResponse(Channel.GET_ENV, { key: 'some_secret' });
console.log('Secret:', secret);
```

---

## cd
[back to the top](#)

**Typedefinition**
```typescript
function cd(path: string): void;
```

> Changes the current Directory. Only Accepts absolute paths.
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
cd(getHomePath());
console.log(fs.getCwd());
cd(getLogDir());
console.log(fs.getCwd());
```

---

## getLogDir
[back to the top](#)

**Typedefinition**
```typescript
function getLogDir(): string;
```

> Returns the logging directory
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
fs.listDirSync(getLogDir()).forEach((el) =>
    el !== 'console.log' ? console.log(el) : null
);
```

---

## getLogFile
[back to the top](#)

**Typedefinition**
```typescript
function getLogFile(): string;
```

> Returns the logging file
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { appendFileSync } from 'fs';
appendFileSync(getLogFile(), 'custom message\n');
```

---

## getPackageDir
[back to the top](#)

**Typedefinition**
```typescript
function getPackageDir(): string;
```

> returns the package direcotry
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
if (fs.isDirSync(join(getPackageDir(), 'node_modules', 'eztube')))
    console.log('eztube is installed');
else console.log('eztube is not installed');
```

---

## arg
[back to the top](#)

```typescript
declare interface ArgOption {
    name: string;
    description?: string;
    key: string;
    background?: string;
    image?: string;
}
declare function arg(
    name: string,
    options?: (string | ArgOption)[],
    autocomplete?: (
        key: string
    ) => Promise<string | undefined> | string | undefined
): Promise<string>;
```

> Gets an argument. If none is present, it asks the user to specify one, using the name and options. When autocomplete is present, it will grab the html from there and display it on the side.
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
console.log('You typed: %s!', await arg('input something!'));
```

---

## hide
[back to the top](#)

**Typedefinition**
```typescript
function hide(): Promise<void>;
```

> Hides the GUI
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
hide();
setTimeout(show, 1000);
```

---

## show
[back to the top](#)

**Typedefinition**
```typescript
function show(): Promise<void>;
```

> Shows the GUI
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
hide();
setTimeout(show, 1000);
```

---

## spawn
[back to the top](#)

**Typedefinition**
```typescript
function spawn(name: string, args: string[], options?: any): void;
```

> Spawns the program with the name `name` and args `args`
>
> Please use this instead of child_process.spawn, as it helps with better cleanup of memory after the script ends
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
spawn('discord', []);
notify('Launcher', 'launched discord');
```

---

## highlight
[back to the top](#)

**Typedefinition**
```typescript
function highlight(code: string, language?: string): string;
```

> Highlights a piece of code. Default language is `typescript`
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const html = `<style>${getHljsStyle('atom-one-dark.css')}</style><pre>${highlight(
    'console.log("Hiiii!");',
    'javascript'
)}</pre>`;
div(html);
```

---

## getHljsStyle
[back to the top](#)

**Typedefinition**
```typescript
function getHljsStyle(style: string): string;
```

> Get's a Highlight.js style. Include it in a `<style>` tag.
>
> **Supports** Linux MacOS Windows

**Example**

```typescript
const html = `<style>${getHljsStyle('atom-one-dark.css')}</style><pre>${highlight(
    'console.log("Hiiii!");',
    'javascript'
)}</pre>`;
div(html);
```

---

## widget
[back to the top](#)

**Typedefinition**
```typescript
function widget(code: string): Promise<string>;
```

> Launches a new widget with `code` as it's html. It returns the `widgetID` so you can later change it.
>
> **Supports**: Linux MacOS Windows

**Example**

**Typedefinition**
```typescript
function getHTML() {
    const now = new Date();
    return `<h1>${now.getHours()}:${now.getMinutes()}:${now.getSeconds()}</h1>`;
}
const w_id = await widget(getHTML());
setInterval(() => updateWidget(w_id, getHTML()), 250);
```

---

## dev
[back to the top](#)

**Typedefinition**
```typescript
function dev(value?: any): Promise<void>;
```

> Launches an empty devtools window. If `value` is provided, it will get logged and `window.obj` and `window.value` will get set to it.
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
dev(JSON.parse(await textarea('Input json object:')));
```

---

## updateWidget
[back to the top](#)

**Typedefinition**
```typescript
function updateWidget(id: string, content: string): Promise<void>;
```

> Update a widget. `id` should be the widgetID and `content` the new HTML.
>
> **Supports**: Linux Windows MacOS

**Example**

**Typedefinition**
```typescript
function getHTML() {
    const now = new Date();
    return `<h1>${now.getHours()}:${now.getMinutes()}:${now.getSeconds()}</h1>`;
}
const w_id = await widget(getHTML());
setInterval(() => updateWidget(w_id, getHTML()), 250);
```

---

## get
[back to the top](#)

**Typedefinition**
```typescript
function get(url: URL | string): Promise<any>;
```

> Make a `get` request to `url`. If a non-2xx code is returned an error will be thrown
>
> Assumes API is going to return either nothing or JSON
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const stars = await get('https://api.github.com/repos/FishingHacks/qrunner')
    .then((json) => json?.stargazers_count);
if (!stars) throw new Error('Could not fetch star amount');
else console.log('Stars in %s: %d!', 'FishingHacks/qrunner', stars);
```

---

## db
[back to the top](#)

**Typedefinition**
```typescript
function db<T extends any[] | Record<PropertyKey, any>>(
    name: string,
    defaultValue: T
): Promise<{ write: () => Promise<void>; value: T }>;
```

> Create a database entry. Database entries are only available to this script. The `name` argument determines the table, the `defaultValue` argument determines the default value, if none is set.
>
> The database is stored in `~/.qrunner/<scriptname>.db.json`. The tables are properties of the global object.
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const { value, write } = db('value', { value: '' });

setTabs(['value', 'set-value']);

onTab('set-value', async () => {
    value.value = await textarea('new value');
    await write();
    setTab('value');
});

onTab('value', () => div(value.value));
```

---

## loader
[back to the top](#)

**Typedefinition**
```typescript
function loader(name: string): {
    updateName(name: string): void;
    stop(name?: string): void;
};
```

> Create a loader. This will display a loader in the user-menu. Close it by calling `stop(...)`, and change the name by calling `updateName(...)` on the returned Object.
>
> Supplying a name to stop will change the name too and stop the loader.
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const l = loader('10');
sleepSync({ seconds: 1 });
for (let i = 9; i > 0; ++i) {
    l.updateName(i.toString());
    sleepSync({ seconds: 1 });
}
l.stop('Timer done!');
```

---

## setTabs
[back to the top](#)

**Typedefinition**
```typescript
interface Tab {
    name: string;
    key: string;
}
function setTabs(tabs: (string | Tab)[]): void;
```

> Sets the tabs the user can choose from. Sets the selected tab to the first one.
>
> **Supports**: Linux Windows MaCOS

**Example**

```typescript
setTabs(['a', 'b']);

onTab('a', async () => await arg('a'));
onTab('b', async () => await arg('b'));
```

---

## removeTabs
[back to the top](#)

**Typedefinition**
```typescript
function removeTabs(): void;
```

> Removes all tabs
>
> **Supports**: Linux Windows MacOS

```typescript
setTabs(['test-tab', 'remove-tabs']);

onTab('remove-tabs', removeTabs);
onTab('test-tab', async () => await arg('test-tab'));
```

---

## onTab
[back to the top](#)

**Typedefinition**
```typescript
function onTab(name: string, cb: () => any): () => void;
```

> Sets the callback that is called when a user selects a tab. Multiple onTab handlers may be registered. Returns a function, which when called, removes the registration.
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
setTabs(['a', 'b']);

onTab('a', async () => await arg('a'));
onTab('b', async () => await arg('b'));
```

---

## div
[back to the top](#)

**Typedefinition**
```typescript
function div(code: string): void;
```

> Set the html of a custom window
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const html = `<style>${getHljsStyle('atom-one-dark.css')}</style><pre>${highlight(
    'console.log("Hiiii!");',
    'javascript'
)}</pre>`;
div(html);
```

---

## resetDiv
[back to the top](#)

**Typedefinition**
```typescript
function resetDiv(): void;
```

> Close that window
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
for (let i = 15; i > 0; --i) {
    div('This will close in ' + i + ' seconds!');
    await sleep({ seconds: 1 });
}
resetDiv(); // alias for div('');
```

---

## setTab
[back to the top](#)

**Typedefinition**
```typescript
function setTab(name: string): void;
```

> Sets the currently selected tab
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
setTabs(['normal', 'cant-reach']);

onTab('cant-reach', () => setTab('normal'));
```

---

## drop
[back to the top](#)

```typescript
declare interface DropFile {
    path: string;
    type: string;
    base64: string;
}
function drop(): Promise<DropFile>;
```

> Opens a filepicker
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const file = await drop();
clipboard.copy(`data:${file.type};base64,${file.base64}`);
notify('Copied', 'Copied data-uri to your clipboard!');
```

---

## edit
[back to the top](#)

**Typedefinition**
```typescript
function edit(path: string): void;
```

> Open a file in the user-configured code editor
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const fsObjKeys = Object.keys(fs);

const file = tmp(JSON.stringify(fsObjKeys), undefined, 'json');
edit(file);
```

---

## onEvent
[back to the top](#)

**Typedefinition**
```typescript
function onEvent<T extends keyof WindowEventMap>(
    name: T,
    cb: (
        widgetId: string | undefined,
        args: [WindowEventMap[T], ...any[]]
    ) => void
): () => void;
```

> Listen to and event
>
> When the event occurred in the div(...) window, widgetId will be undefined
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
let unregister = () => {};

unregister = onEvent('close', (w_id) => {
    if (w_id) console.log('widget(...) with id %s closed', w_id);
    else console.log('div(...) closed');
    unregister();
});
```

---

## closeWidget
[back to the top](#)

**Typedefinition**
```typescript
function closeWidget(widgetId: string): void;
```

> Closes a widget
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const w_id = await widget('<p>10</p>');
await sleep({ seconds: 1 });
for (let i = 9; i > 0; --i) {
    updateWidget(w_id, '<p>' + i + '</p>');
    await sleep({ seconds: 1 });
}
closeWidget(w_id);
```

---

## startDrag
[back to the top](#)

**Typedefinition**
```typescript
function startDrag(file: string): void;
```

> Start dragging the file supplied with the `file` argument
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
import { join } from 'path';
startDrag(join(getLogDir(), 'console.log'));
```

---

## textarea
[back to the top](#)

**Typedefinition**
```typescript
function textarea(name: string): Promise<string>;
```

> Get input from a textarea (multi-line input field)
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
div(await textarea('HTML code:'));
```

---

## tmp
[back to the top](#)

**Typedefinition**
```typescript
function tmp(content: string, name?: string, extension?: string): string;
```

> Create a temporary file
>
> **Supports**: Linux Windows MacOS

**Example**

```typescript
const fsObjKeys = Object.keys(fs);

const file = tmp(JSON.stringify(fsObjKeys), undefined, 'json');
edit(file);
```

---

## API Namespace
[back to the top](#)

> All above-mentioned functions are available in the API namespace. This means, you can call [`widget(...)`](#widget) and [`API.widget(...)`](#widget) and it will do the exact same.
