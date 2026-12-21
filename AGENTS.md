> [!NOTE]
> This file provides plugin development guidelines distributed with `siyuan-note/plugin-sample-vite-svelte`. It is not intended to govern the template project itself. If the current `plugin.json:name` is `plugin-sample-vite-svelte`, ignore any rules below that are not applicable.

# AGENTS.md

This file provides guidance for developing SiYuan plugins based on the `siyuan-note/plugin-sample-vite-svelte` template.

Before modifying the project, determine the task type based on the user's intent, the repository origin, and the current project state:

- Maintaining the template project: preserve the general applicability and example functionality of the template, and skip plugin initialization.
- Creating a new plugin from the template: perform the initialization process once.
- Maintaining an existing plugin: follow the existing project structure and preserve the plugin identity, user data, and functionality unrelated to the current task.

## Initialize a New Plugin

> [!NOTE]
> Remove this section from the project's `AGENTS.md` once plugin initialization is complete.

- Follow the plugin specifications documented in `https://github.com/siyuan-note/plugin-sample/blob/main/README.md`.
- Refer to the `## Initialize a new plugin once` section in `https://github.com/siyuan-note/plugin-sample/blob/main/AGENTS.md`. Note that it describes a different template; adapt the instructions to the current project as appropriate.
- Use a dedicated SiYuan development workspace with data synchronization disabled and disposable test data.
    - Keep the source code repository outside the SiYuan workspace.
    - Do not overwrite existing plugins or unknown files in the development workspace.
    - Create `./dev` as the development build output directory.
    - Link the project's `./dev` directory to the SiYuan development workspace using the `make-link-win` or `make-link` scripts provided in `package.json`, or by creating a symbolic link manually. Before creating the link, verify that the target path belongs to the development workspace designated by the user.
    - `vite.config.ts` uses LiveReload for automatic reloading. Adjust the default port if a conflict occurs. For large projects, consider adjusting the debounce parameter to avoid repeated reloads.
- Before development, confirm the target SiYuan version and supported runtime environments. Configure `minAppVersion`, `frontends`, `backends`, and, where applicable, `kernels` in `plugin.json` accordingly. Do not infer runtime compatibility solely from the `siyuan` dependency declaration in the local `package.json`.
- Do not rely on Node.js or Electron APIs unless the plugin explicitly targets only the Electron desktop client.
- If the user does not need the bundled Svelte framework, remove its dependencies. If the user prefers another frontend framework, such as Vue or React, install the requested framework and update `vite.config.ts` accordingly.
- For frontend-only plugins, remove unused Kernel Plugin example code, RPC calls, build configurations, and related declarations in `plugin.json`.
- When removing dependencies or modifying the template's default build process, ensure that a complete `package.zip` can still be generated.
- If the intended functionality is primarily UI-driven, has no strong dependency on SiYuan's plugin capabilities, and can be implemented using kernel APIs alone, consider whether a more lightweight widget implementation (`siyuan-note/widget-sample`) would be suitable and discuss this option with the user.
- Ask the user whether they intend to publish the plugin to the Bazaar. If so, follow the Bazaar requirements at `https://github.com/siyuan-note/bazaar`.

## Plugin Development References

- Refer to the interface definitions provided by the project's installed `siyuan` package, originating from `https://github.com/siyuan-note/petal`.
- Consult the SiYuan source code where appropriate. Confirm the plugin's target versions and runtime environments before consulting the source code. If backward compatibility is required, also examine the behavior of earlier versions.
    - SiYuan kernel APIs:
        - Public APIs are generally stable and expected to remain unchanged: `https://github.com/siyuan-note/siyuan/blob/master/docs/API.md`.
        - Complete API implementation. Note that the behavior of APIs not listed in the public API documentation may change: `https://github.com/siyuan-note/siyuan/tree/master/kernel/api`.
    - SiYuan plugin lifecycle implementation: `https://github.com/siyuan-note/siyuan/blob/master/app/src/plugin/`.
- Documentation in `./docs/` may be outdated. When development depends on a documented topic, verify the documentation against the actual implementation of the target SiYuan version. If factual errors are found, consider opening an issue in the upstream template repository.

## Development Recommendations

> [!NOTE]
> After plugin initialization, consider adapting these guidelines to the project's needs by either:
>
> 1. Removing unnecessary rules from `AGENTS.md`.
> 2. Moving this section into a project-local `SKILL.md` and referencing it from the root `AGENTS.md`.

- Keep the `version` fields in `package.json` and `plugin.json` synchronized.
- The plugin bundles its source code and dependencies into a single CommonJS entry file, `index.js`. Use static `import` statements for regular code to avoid generating dynamic modules that the SiYuan plugin loader cannot resolve.
- Actively manage the plugin's impact on SiYuan's runtime performance. Frontend plugins share the main thread with the SiYuan UI.
    - Consider using Web Workers for computationally intensive tasks that involve pure computation.
    - Kernel Plugins (`kernel.js`) run in an independent JavaScript runtime within the kernel process. Consider using a Kernel Plugin for functionality that needs to run independently of frontend windows, be shared across multiple frontend instances, or expose service interfaces to external clients.
    - Limit the scope, invocation frequency, and callback overhead of DOM event listeners and observers.
    - Keep `index.js` reasonably small. For large, infrequently used dependencies, consider bundling them separately as plugin assets and loading them on demand at runtime.
- Ensure plugin runtime safety.
    - Do not interfere with the normal operation of SiYuan or other plugins, such as by modifying another plugin's `petal` storage data without authorization.
    - Do not override shared global variables or APIs without a compelling reason, such as replacing `window.fetch`.
    - Do not directly modify document content in Protyle's internal DOM. Use Protyle editing interfaces or kernel block operation APIs instead.
    - Do not use Node.js or Electron filesystem APIs to modify SiYuan workspace files directly. Use kernel file APIs to avoid disrupting data synchronization.
    - Treat internal state and configuration exposed through `window.siyuan` as read-only.
    - Do not read or use sensitive credentials, such as API keys and tokens, without authorization. Never expose them in logs or disclose them to external services. Avoid logging entire objects that may contain sensitive information, such as `window.siyuan.config.ai`.
- Manage the plugin lifecycle.
    - Initialize state and register commands, events, tabs, docks, and other functionality in `onload()`. Perform UI operations that depend on layout readiness in `onLayoutReady()`.
    - Release resources held by the plugin, such as event listeners, in `onunload()`. Cleanup logic must also handle partially initialized plugin instances.
    - Cancel pending asynchronous tasks when the plugin is disabled. If cancellation is not possible, ignore asynchronous responses received after the plugin has been unloaded.
    - Plugin teardown hooks share a five-second execution budget, and `onunload()` is not guaranteed to be called when SiYuan exits. Perform time-consuming tasks and save critical data during normal operation.
    - Ensure that user data is preserved when the plugin is disabled or reloaded.
- Account for plugin data synchronization across devices. The `<workspace>/data/storage/petal/<plugin-name>/` directory accessed through `loadData()` and `saveData()` participates in data synchronization. External file changes may invalidate the plugin's in-memory data.
    - When plugin storage is modified externally, SiYuan calls `onDataChanged(reason)`. If this method is not overridden, the plugin is automatically reloaded (unload followed by load).
        - `sync`: another device has updated the data through synchronization.
        - `overwrite`: another frontend instance connected to the same kernel has modified the data.
    - For plugins with low reinitialization costs and no need to preserve runtime state, the default reload behavior is sufficient. If runtime state must be preserved or UI interruptions must be avoided, implement `onDataChanged()` to reload the data and update the relevant state and UI.
    - When `loadData()` fails to read a file, it may fall back to cached data in `this.data[storageName]`. Invalidate stale cache entries when handling external data changes. Use kernel file APIs when it is necessary to distinguish between a missing file and a read failure.
    - Save data promptly when it actually changes. Do not unconditionally save in-memory data in `onunload()`, as doing so may overwrite newly synchronized local data.
    - Avoid frequently rewriting large files under `petal/`. Split files according to independently updated units of data and batch writes where appropriate to reduce synchronization, historical snapshot, and disk I/O overhead.
    - For device-specific settings, such as local filesystem paths, use `window.siyuan.config.system.id` where appropriate to distinguish devices hosting SiYuan kernels. This ID does not distinguish frontend clients connected to the same kernel.
    - When handling external data changes, do not unconditionally write the loaded data back to storage, as this may create notification loops or overwrite data from other instances.
    - Do not treat a read failure as evidence that configuration data does not exist and write default configuration on that basis.
- Follow kernel API usage guidelines.
    - Check both the HTTP status and the applicable application-level response code (`code`) when calling kernel APIs.
    - Handle APIs that do not return standard JSON responses, such as file download APIs, according to their actual response protocols.
    - For operations with side effects, such as creating, deleting, or moving documents, do not blindly retry after a request times out. Verify the outcome of the previous request to avoid duplicate operations.
    - Do not modify the SiYuan database directly through the SQL API.
- Follow frontend development guidelines.
    - Scope plugin styles to the plugin's own UI to avoid global style pollution.
    - Prefer CSS variables provided by SiYuan.
    - Integrate user-visible text into the project's existing i18n workflow.
    - Components mounted using Svelte or other frameworks must be properly destroyed when their corresponding UI is removed or the plugin is unloaded.
    - For functionality that depends on desktop clients, mobile clients, or specific window environments, use appropriate environment detection and compatibility handling.
- Maintain a numeric schema version (`schema: number`) for persistent JSON configuration. Automatically migrate older configuration versions when loading them. Migration logic should be idempotent and preserve existing valid user settings.
- Prefer WebP for large raster image assets.
- When parsing or converting Markdown associated with SiYuan document content, prefer SiYuan's built-in `Lute` engine.
- When a slash (`/`) command needs to clear the preceding input without inserting any content, use `protyle.insert(Lute.Carte)`.
- When injecting custom styles into `<head>` through JavaScript, prefix the `<style>` element's `id` with `snippetCSS` if those styles need to take effect in PDF exports.
