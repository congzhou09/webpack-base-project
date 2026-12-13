## webpack-base-project

> [!WARNING]
> **This project is no longer maintained.** It is kept as a reference for webpack configuration only.
>
> Why:
>
> 1. **Vite is mature.** It is production-ready, and most of the tooling this project wires up by hand (Babel, loaders, PostCSS, minification) is built in. Using Vite for dev and webpack for builds is no longer necessary.
> 2. **The "whole toolchain as one dependency" pattern of [brick-cli](./package/README.md) relies on dependency hoisting**, which pnpm (strict mode) and Yarn Berry (PnP) don't do. The community has moved away from this pattern too (create-react-app is deprecated, Vue CLI is in maintenance mode).
> 3. **Keeping many similar projects up to date no longer needs a shared base project.** Automated update PRs (e.g. Renovate), shared config packages (e.g. @antfu/eslint-config) and monorepo version catalogs (e.g. pnpm catalogs) cover it.
>
> Alternatives:
>
> - Scaffolding: [create-vite](https://vite.dev/guide/), [create-vue](https://github.com/vuejs/create-vue); [Rsbuild](https://rsbuild.dev/) if you still need the webpack ecosystem.
> - Shared configs: publish your own ESLint config (flat config), `tsconfig` base (`extends`) and Vite preset packages.
> - Dependency updates across projects: [Renovate](https://docs.renovatebot.com/) (with a shared preset) or Dependabot; [pnpm catalogs](https://pnpm.io/catalogs) for a monorepo.

● Web-front base project containing whole dependencies and configs for environments of dev, site and prod.

● Each git branch maintains the project with corresponding framework.

| branch |  framework   |
| :----: | :----------: |
| master | no framework |
|  vue   |     vue      |
| react  |    react     |

● Features supported is listed in the table below. <b>Feel free to access "/build" directory and relating config files for more detail.</b>

<table>
<tr>
<th>Feature</th>
<th>ps</th>
</tr>
<tr>
<td> webpack-dev-server </td>
<td> ◇configurations are in "/build"  </td>
</tr>
<tr>
<td> vite devServer </td>
<td> ◇using "/index.html" as the entry  </td>
</tr>
<tr>
<td> compile using webpack  </td>
<td>
◇"src/index.js" as the default compiling entry<br>
◇"/dist" as the default compiling outcomes directory<br>
◇with webpack configs: splitChunks, runtimeChunk  <br>
</td>
</tr>
<tr>
<td> webpack compiling tools</td>
<td>
◇Babel <br>
◇TypeScript <br>
◇Less<br>
◇Sass<br>
◇PostCSS<br>
◇thread-loader<br>
</td>
</tr>
<tr>
<td> code quality and style tools </td>
<td> 
◇ESLint<br>
◇EditorConfig<br>
◇Prettier<br>
</td>
</tr>
<tr>
<td> general </td>
<td>
◇cross-env<br>
◇gzip copies<br>
◇static resource files in "/static" folder<br>
◇css extracted to files<br>
◇minimized textual files<br>
</td>
</tr>
<tr>
<td> tool </td>
<td> 
◇webpack-bundle-analyzer<br>
◇progress-bar-webpack-plugin<br>
◇speed-measure-webpack-plugin<br>
◇jest <br>
</td>
</tr>
</table>

● There is a serie of [packages](https://github.com/congzhou09/webpack-base-project/blob/master/package/README.md) used to organize web-front projects using templates here.
