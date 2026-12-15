# Carcup

A Top Trumps-style card game prototype. The [Godot project](project.godot) is the game experiment; the React/Vite app in the same repository is a separate web scaffold.

## Explore the prototype

- **Godot:** import `project.godot` in the Godot editor and inspect the game assets and scenes.
- **Web:** use Node.js and npm, then run the Vite scripts defined in [`package.json`](package.json).

~~~sh
npm install
npm run dev
npm run build
~~~

The [current React component](src/App.jsx) renders placeholder content. The [Express file](server.js) contains unimplemented login and game-creation handlers; it is not a functional backend or part of the web quick start.
