# INTRODUCTION

This is a guide on how to run and maintain the old Studio9 frontend projects, which were built in a complicated way and often break, especially now in 2025. Most were built using Gulp, a JS task-based bundler.

## On your computer, you will need:

- **Node.js** (and npm, npx. Both come with Node.js)
- **Gulp** (old and janky JS bundler, basically; learn what it is, at least an introductory article or video)
- **XAMPP/WAMP/MAMP** server stack (you will use this to serve PHP files that exist in all of the projects)

For a lot of old projects, try to prefer an old version of node, projects *janosik*, *miriki* and *innex* all use Node v10.24.1. With that comes its own version of npm - v6.14.12.

I am not as of yet sure what the other projects will need, most likely the same old Node version but be prepared to be surprised.

## Installing Node

The standard way is to use *NVM* (Node Version Manager). However, that may fail to install old versions of node, for whatever reason, so you might be forced to use *Volta*, a different version manager (or some other than Volta if that fails too). If that does not work, try installing it manually by visiting [Node.js download page](https://nodejs.org/en/download/) and selecting the 10.24.1 version. With each install of Node comes its specific associated version of npm and npx.

The last option should be taken as last resort, it will be annoying because you will have to manually switch versions without a version manager when working on newer projects that use node v22+, for instance.

## Running the project

Each project has a `README.md` file, in theory. Mainly just read the *Quick start* section. These README files are fairly similar but have subtle differences! Make sure you actually locate your projects inside the appropriate XAMPP/WAMP/MAMP `htdocs/` folder, you will avoid a lot of hassle with giving Apache permissions to your directories, if you locate them elsewhere, it isn't worth it.

**IMPORTANT** run gulp commands with 'npx'
✔ `npx gulp serve` 
❌ `gulp serve`

Prefix with ``npx``, it will make sure you are not touching any global packages of gulp, if you happen to have those installed.

## Sometimes projects work on Windows, but not on MacOS

Project *janosik* has not worked on MacOS for me initially, but works in the original configuration [^1] (and with the right Node version, of course) on my Windows 10 laptop.

I only managed to run *janosik* on MacOS when I **replaced the entirety of the config files** for it for those from another project — *miriki*. Replace config files, npm uninstall everything, delete node_modules/ and then run `npm install`.

There is always a cumbersome option of getting a project to work this way without errors. But getting it back to git requires you restore the original project build files [^1] and then push and merge. This should ensure the person originally working on it will still be able to run it and it seems sensible for certain old projects that do not update too frequently.

For projects that do update or require significant overhaul and that also do not work with the original config files, I would recommend starting a new GIT repo with the config files that *work for your machine!*, since you're going to have to afford yourself some comfort in not having to deal with all this shit all the time.


## Turning off parts of gulp

This is where knowing a bit of gulp can help. Gulp uses 'tasks' to build a pipeline of actions that happen in order or in parallel and the result is either a build or a live service recompilation (similar to Vite or Webpack).

Sometimes parts of gulp might crash on a graphic, mostly SVG but even PNG happened to crash the build process. It is easier to just skip image optimization on a graphic than to try to fix the graphic or fix your packages. inside gulp tasks you can call `this.emit("end")` and that will basically skip to the last command in the task, which tends to be `.pipe(gulp.dest(PATHNAME))` — that puts the file currently processed by the task into the desired destination folder.

If you want to debug it or introduce more logic to your tasks, you need various other gulp packages such as `gulp-plumber` or `gulp-if`. Learn more about those if gulp misbehaves.

[^1]: By 'config files' I mean: ``.htaccess, gulpfile.js, gulp-config.json, package.json, package-lock.json``
