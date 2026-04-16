# pack.lua

Implement 80% of `lazy.nvim` mostly used features in <150 lines.

## What is it

It's a small lua file that sits in your nvim config that wraps `vim.pack` APIs introduced in v0.12, to support lazy loading plugins on keys, commands, events, and to allow organizing plugin configurations in a way similar to `lazy.nvim` specs.

It can be copied to your own config to help you organize `vim.pack` plugin configurations, or used for learning how lazy-loading is implemented.

It is not a plugin or plugin manager.

## Why

Coming from `lazy.nvim`, I liked its declarative plugin spec to group plugin specific keymaps, configs, dependencies, lazyloading logic in one object. Calling `vim.pack.add` directly requires large changes to my plugin specs and makes the configuration more imperative.

### Why another wrapper / why not a plugin manager

There are other plugin managers that wrap `vim.pack`, although if you are considering `vim.pack`, you might be interested in reducing third party dependencies and understand what is added to your config.

### Why not keep using lazy.nvim

I always wanted "lazy-install" in addition to lazy load, and `lazy.nvim` doesn't support it. This may or may not be a problem for you: when installing nvim on fresh new VMs, I don't want to always clone my 80+ plugins everywhere. For example, I only occasionally need `kulala.nvim` and don't need it on every server where I use neovim. When I do need it, I want it to be installed on demand after pressing my keybinding that calls kulala.

Before looking into details, I want to first thank the neovim team and Folke. Many ideas and code & logic here is copied from Folke's `lazy.nvim`. `lazy.nvim` and `vim.pack` are great, and if they are working for you as is, there is no need to modify your config.

## How to use `pack.lua`

#### 1. Copy `pack.lua` to `lua/pack.lua` in your config

#### 2. Define plugin specs in `lua/plugins/xxx.lua`

```lua
-- lua/plugins/my-plugin.lua
return {
    {
        "org/repo",                                       -- required: plugin source. GitHub org/repo or full URL
        name = "repo",                                    -- optional: plugin name, passthrough to vim.pack.add
        version = "v1.0",                                 -- optional: passthrough to vim.pack.add
        install = false,                                  -- optional: if false, delay plugin install to plugin load time. true by default
        lazy = false,                                     -- optional: if false, load immediately at startup. true by default
        dependencies = { "dep-name" },                    -- optional: list of plugin names to load first on plugin load. dependencies must be declared as specs separately
        event = { "InsertEnter", "FileType qf" },         -- optional: list of autocmd events that trigger plugin loading
        cmd = { "RunPlugin" },                            -- optional: list of commands that trigger plugin loading
        keys = {                                          -- optional: passthrough to vim.keymap.set. list of keymaps that trigger plugin loading
            { "n", "<leader>a", "<cmd>RunPlugin<cr>" },
            { "n", "<leader>b" },                         -- RHS is optional to only trigger plugin loading without defining action
        },
        build = function() end,                           -- optional: called after plugin install or update
        init = function() end,                            -- optional: called before any plugin is loaded
        config = function() end,                          -- optional: called after the plugin is loaded
    },
}
```

#### 3. Call `setup()` in your `init.lua`

```lua
-- init.lua
require("pack").setup()
```

### What's missing

The wrapper only supports essential features from `lazy.nvim`. Although most features can be added, it is meant to be minimal and not used as a compatibility layer.

It does not support:

- create stub modules to load plugins on `require()` function calls
- `opts`, `cond`, `enabled`, `priority`
- full plugin specs in `dependencies`. only plugin names allowed
- using different spec value types (ie. `cmd` is a string array, it cannot be a string)
- `VeryLazy` and other custom events
- `lazy.lua`, `rockspec`, `pkg.json`, local plugins
- other features that I'm not aware of

Regarding performance, the startup time is trivially faster using this than using `lazy.nvim` for me. But `lazy.nvim` has sophisticated optimizations for plugins installation and startup, and I won't be surprised if `lazy.nvim` is much faster in general.

Additionally, I stopped committing my lockfile to git, because it's different on different machines with lazy-install. `vim.pack` would always install missing plugins declared in the lockfile and add all installed plugins to the lockfile, making it hard to manage one copy for all installations.

## How to create the `lua/pack.lua` file

### Step 1. Create file skeleton and setup function in `lua/pack.lua` file

```lua
-- store plugin specs (map of plugin name to its spec) and list of loaded plugin names globally for lazy loading
local M, specs, loaded = {}, {}, {}

local function to_pack_spec(spec)
    -- we only need to pass src, name, version fields from our spec to vim.pack.add
    return { src = spec[1]:match("^https?://") and spec[1] or ("https://github.com/" .. spec[1]), name = spec.name, version = spec.version }
end

-- to load a plugin: 1) load plugin dependencies, 2) load plugin, 3) run plugin config callback
local function load_plugin(spec, defer)
    -- not yet implemented
end

-- group plugins by their spec.event, and create stub events that load all plugins registered to the event
local function stub_events(queue)
    -- not yet implemented
end

-- create stub commands and keymaps
local function setup_lazy(spec, load_queue, event_queue)
    -- not yet implemented
end

function M.setup()
    -- in our setup function, we keep track of which required plugins are not yet installed
    local installed, to_install, event_queue, load_queue, build_queue = {}, {}, {}, {}, {}

    for name in vim.fs.dir(vim.fn.stdpath("data") .. "/site/pack/core/opt/") do installed[name] = true end
    for name, type in vim.fs.dir(vim.fn.stdpath("config") .. "/lua/plugins") do
        if type == "file" and name:match("%.lua$") then
            for _, spec in ipairs(require("plugins." .. name:gsub("%.lua$", ""))) do
                spec.name = spec.name or spec[1]:match("[^/]+$")
                specs[spec.name] = spec
                -- for each plugin spec we found in .config/nvim/lua/plugins/xxx.lua,
                -- we add it to the install queue if required, setup lazy loading, and call its init function.
                if spec.install ~= false and not installed[spec.name] then
                    table.insert(to_install, to_pack_spec(spec))
                end
                setup_lazy(spec, load_queue, event_queue)
                if spec.init then spec.init() end
            end
        end
    end
    -- why not create stub events like keymaps and cmd as part of setup_lazy?
    -- Because that would create one autocmd per `spec.event` element. We want
    -- to create one autocmd for each distinct `spec.event`, which must be done
    -- after we've read all specs.
    stub_events(event_queue)

    -- this is for the plugins' `build` callback
    vim.api.nvim_create_autocmd("PackChanged", {
        callback = function(event)
            if event.data.kind ~= "install" and event.data.kind ~= "update" then return end
            local spec = specs[event.data.spec.name]
            if not spec or not spec.build then return end
            -- git clones can still be happening if build_queue is present, we cannot build yet
            -- since dependencies might not be cloned
            if build_queue then table.insert(build_queue, spec) else spec.build() end
        end,
    })

    if #to_install > 0 then vim.pack.add(to_install, { load = false, confirm = false }) end
    for _, spec in ipairs(build_queue) do spec.build() end
    for _, spec in ipairs(load_queue) do load_plugin(spec, true) end
    build_queue = nil
end

-- expose API for programmatically loading lazy plugins
function M.load(names) for _, name in ipairs(names) do load_plugin(specs[name]) end end

return M
```

### Step 2. Implement `setup_lazy`

```lua
local function setup_lazy(spec, load_queue, event_queue)
    -- add to the load queue: if the plugin wants to load immediately, we load it after its installation and build
    if spec.lazy == false then
        if spec.keys then for _, k in ipairs(spec.keys) do vim.keymap.set(unpack(k)) end end
        return table.insert(load_queue, spec)
    end
    -- add to the events queue: we create autocmd stubs after all specs are processed,
    -- so we get one autocmd per distinct event instead of one per spec
    if spec.event then
        for _, event in ipairs(spec.event) do
            if not event_queue[event] then event_queue[event] = {} end
            table.insert(event_queue[event], spec)
        end
    end
    -- create stub keymaps: when pressed, 1) replace all stubs user mappings, 2) load the plugin, 3) replay the key.
    if spec.keys then
        for _, mapping in ipairs(spec.keys) do
            vim.keymap.set(mapping[1], mapping[2], function()
                for _, k in ipairs(spec.keys) do
                    -- if user omitted RHS (3rd argument), then just delete the stubs instead of replacing it.
                    if k[3] then vim.keymap.set(unpack(k)) else vim.keymap.del(k[1], k[2]) end
                end
                load_plugin(spec)
                vim.api.nvim_feedkeys(vim.api.nvim_replace_termcodes(mapping[2], true, true, true), "i", false)
            end)
        end
    end
    -- create stub commands: when called, 1) delete all stubs, 2) load the plugin, 3) replay the command
    -- 1) and 2) are used for complete function as well
    if spec.cmd then
        for _, cmd in ipairs(spec.cmd) do
            vim.api.nvim_create_user_command(cmd, function(ev)
                for _, c in ipairs(spec.cmd) do pcall(vim.api.nvim_del_user_command, c) end
                load_plugin(spec)
                local command = { cmd = cmd, bang = ev.bang, mods = ev.smods, args = ev.fargs }
                if ev.range == 1 then
                    command.range = { ev.line1 }
                elseif ev.range == 2 then
                    command.range = { ev.line1, ev.line2 }
                elseif ev.count >= 0 then
                    command.count = ev.count
                end
                vim.cmd(command)
            end, {
                bang = true,
                nargs = "*",
                range = true,
                complete = function(_, line)
                    for _, c in ipairs(spec.cmd) do pcall(vim.api.nvim_del_user_command, c) end
                    load_plugin(spec)
                    return vim.fn.getcompletion(line, "cmdline")
                end,
            })
        end
    end
end
```

### Step 3. Implement `stub_events`

```lua
-- this is heavily copied from lazy.nvim
local function stub_events(queue)
    -- build the chain of events to replay after loading plugins.
    -- e.g. a FileType trigger should replay BufReadPre -> BufReadPost -> FileType
    -- so newly loaded plugins receive the full event sequence.
    -- this is not the full chain and there are other possibilities, but it covers most of the use cases.
    -- we snapshot existing autocmd groups before loading so we can skip them during replay to avoid double-firing.
    local get_event_chain = function(event, buf, data)
        local chain = {}
        local event_triggers = { FileType = "BufReadPost", BufReadPost = "BufReadPre" }
        while event do
            local groups = {}
            if event ~= "FileType" then
                for _, autocmd in ipairs(vim.api.nvim_get_autocmds({ event = event })) do
                    if autocmd.group_name then groups[autocmd.group_name] = true end
                end
            end
            table.insert(chain, 1, { event = event, buffer = buf, exclude = groups, data = data })
            data = nil
            event = event_triggers[event]
        end
        return chain
    end

    -- create autocmd stubs: when triggered,
    -- 1) stub self-deletes, 2) load the plugins that specified this event, 3) replay the event chain
    for event, event_specs in pairs(queue) do
        local event_name, pattern = event:match("^(%S+)%s+(.+)$")
        vim.api.nvim_create_autocmd(event_name or event, {
            pattern = pattern,
            once = true,
            desc = "Pack lazy " .. event,
            callback = function(ev)
                local chain = (event_name or event) ~= "User" and get_event_chain(ev.event, ev.buf, ev.data) or {}
                for _, spec in ipairs(event_specs) do load_plugin(spec) end
                -- replay the event chain, skipping pre-existing groups to avoid double-firing
                for _, opts in ipairs(chain) do
                    if next(opts.exclude) == nil then
                        vim.api.nvim_exec_autocmds(opts.event, {
                            buffer = opts.buffer,
                            modeline = false,
                            data = opts.data,
                        })
                    else
                        -- fire only newly registered groups (those not in the exclude snapshot)
                        local done = {}
                        for _, autocmd in ipairs(vim.api.nvim_get_autocmds({ event = opts.event })) do
                            local id = autocmd.event .. ":" .. (autocmd.group or "")
                            if autocmd.group and not done[id] and not opts.exclude[autocmd.group_name] then
                                done[id] = true
                                vim.api.nvim_exec_autocmds(opts.event, {
                                    buffer = opts.buffer,
                                    group = autocmd.group_name,
                                    modeline = false,
                                    data = opts.data,
                                })
                            end
                        end
                    end
                end
            end,
        })
    end
end
```

### Step 4. Implement `load_plugin`

```lua
-- `defer` means should we defer executing `plugin/`, `ftdetect/` directories in the plugin immediately.
-- Default behavior is to skip them during init.lua, and nvim will load those directories during load-plugins
-- initialization. For our usecase, the only time defer is true is when we call load_plugin(load_queue) in setup().
-- for more information read :h :packadd and :h :vim.pack.add
local function load_plugin(spec, defer)
    if loaded[spec.name] then return end
    loaded[spec.name] = true
    for _, dep in ipairs(spec.dependencies or {}) do load_plugin(specs[dep], defer) end
    if spec.install == false then
        -- not sure if already installed, we need to call vim.pack.add to install this plugin now, in order to load it
        vim.pack.add({ to_pack_spec(spec) }, { confirm = false })
    else
        -- otherwise we can directly call packadd and skip vim.pack.add overheads of syncing lockfile etc
        vim.cmd.packadd({ spec.name, bang = defer })
    end
    -- after the plugin is loaded, we can call its callback to config/setup
    -- why not use the `vim.pack.Spec.load` function? same reason to avoid lockfile sync from calling vim.pack.add
    if spec.config then spec.config() end
end
```

### All together

<details>
<summary>pack.lua</summary>

```lua
local M, specs, loaded = {}, {}, {}

local function to_pack_spec(spec)
    return { src = spec[1]:match("^https?://") and spec[1] or ("https://github.com/" .. spec[1]), name = spec.name, version = spec.version }
end

local function load_plugin(spec, defer)
    if loaded[spec.name] then return end
    loaded[spec.name] = true
    for _, dep in ipairs(spec.dependencies or {}) do load_plugin(specs[dep], defer) end
    if spec.install == false then
        vim.pack.add({ to_pack_spec(spec) }, { confirm = false })
    else
        vim.cmd.packadd({ spec.name, bang = defer })
    end
    if spec.config then spec.config() end
end

local function stub_events(queue)
    local get_event_chain = function(event, buf, data)
        local chain = {}
        local event_triggers = { FileType = "BufReadPost", BufReadPost = "BufReadPre" }
        while event do
            local groups = {}
            if event ~= "FileType" then
                for _, autocmd in ipairs(vim.api.nvim_get_autocmds({ event = event })) do
                    if autocmd.group_name then groups[autocmd.group_name] = true end
                end
            end
            table.insert(chain, 1, { event = event, buffer = buf, exclude = groups, data = data })
            data = nil
            event = event_triggers[event]
        end
        return chain
    end

    for event, event_specs in pairs(queue) do
        local event_name, pattern = event:match("^(%S+)%s+(.+)$")
        vim.api.nvim_create_autocmd(event_name or event, {
            pattern = pattern,
            once = true,
            desc = "Pack lazy " .. event,
            callback = function(ev)
                local chain = (event_name or event) ~= "User" and get_event_chain(ev.event, ev.buf, ev.data) or {}
                for _, spec in ipairs(event_specs) do load_plugin(spec) end
                for _, opts in ipairs(chain) do
                    if next(opts.exclude) == nil then
                        vim.api.nvim_exec_autocmds(opts.event, { buffer = opts.buffer, modeline = false, data = opts.data })
                    else
                        local done = {}
                        for _, autocmd in ipairs(vim.api.nvim_get_autocmds({ event = opts.event })) do
                            local id = autocmd.event .. ":" .. (autocmd.group or "")
                            if autocmd.group and not done[id] and not opts.exclude[autocmd.group_name] then
                                done[id] = true
                                vim.api.nvim_exec_autocmds(opts.event, { buffer = opts.buffer, group = autocmd.group_name, modeline = false, data = opts.data })
                            end
                        end
                    end
                end
            end,
        })
    end
end

local function setup_lazy(spec, load_queue, event_queue)
    if spec.lazy == false then
        if spec.keys then for _, k in ipairs(spec.keys) do vim.keymap.set(unpack(k)) end end
        return table.insert(load_queue, spec)
    end
    if spec.event then
        for _, event in ipairs(spec.event) do
            if not event_queue[event] then event_queue[event] = {} end
            table.insert(event_queue[event], spec)
        end
    end
    if spec.keys then
        for _, mapping in ipairs(spec.keys) do
            vim.keymap.set(mapping[1], mapping[2], function()
                for _, k in ipairs(spec.keys) do if k[3] then vim.keymap.set(unpack(k)) else vim.keymap.del(k[1], k[2]) end end
                load_plugin(spec)
                vim.api.nvim_feedkeys(vim.api.nvim_replace_termcodes(mapping[2], true, true, true), "i", false)
            end)
        end
    end
    if spec.cmd then
        for _, cmd in ipairs(spec.cmd) do
            vim.api.nvim_create_user_command(cmd, function(ev)
                for _, c in ipairs(spec.cmd) do pcall(vim.api.nvim_del_user_command, c) end
                load_plugin(spec)
                local command = { cmd = cmd, bang = ev.bang, mods = ev.smods, args = ev.fargs }
                if ev.range == 1 then
                    command.range = { ev.line1 }
                elseif ev.range == 2 then
                    command.range = { ev.line1, ev.line2 }
                elseif ev.count >= 0 then
                    command.count = ev.count
                end
                vim.cmd(command)
            end, {
                bang = true,
                nargs = "*",
                range = true,
                complete = function(_, line)
                    for _, c in ipairs(spec.cmd) do pcall(vim.api.nvim_del_user_command, c) end
                    load_plugin(spec)
                    return vim.fn.getcompletion(line, "cmdline")
                end,
            })
        end
    end
end

function M.setup()
    local installed, to_install, event_queue, load_queue, build_queue = {}, {}, {}, {}, {}

    for name in vim.fs.dir(vim.fn.stdpath("data") .. "/site/pack/core/opt/") do installed[name] = true end
    for name, type in vim.fs.dir(vim.fn.stdpath("config") .. "/lua/plugins") do
        if type == "file" and name:match("%.lua$") then
            for _, spec in ipairs(require("plugins." .. name:gsub("%.lua$", ""))) do
                spec.name = spec.name or spec[1]:match("[^/]+$")
                specs[spec.name] = spec
                if spec.install ~= false and not installed[spec.name] then
                    table.insert(to_install, to_pack_spec(spec))
                end
                setup_lazy(spec, load_queue, event_queue)
                if spec.init then spec.init() end
            end
        end
    end
    stub_events(event_queue)

    vim.api.nvim_create_autocmd("PackChanged", {
        callback = function(event)
            if event.data.kind ~= "install" and event.data.kind ~= "update" then return end
            local spec = specs[event.data.spec.name]
            if not spec or not spec.build then return end
            if build_queue then table.insert(build_queue, spec) else spec.build() end
        end,
    })

    if #to_install > 0 then vim.pack.add(to_install, { load = false, confirm = false }) end
    for _, spec in ipairs(build_queue) do spec.build() end
    for _, spec in ipairs(load_queue) do load_plugin(spec, true) end
    build_queue = nil
end

function M.load(names) for _, name in ipairs(names) do load_plugin(specs[name]) end end

return M
```
</details>

### Bonus

Extra command that may be helpful.

```lua
-- add it inside setup() function to create a :PackClean command
-- when called without arguments, deletes all plugins and their entries in the lockfile if they are no longer part of your plugin specs
-- when called with plugin names, deletes the given plugins and their entries in the lockfile
vim.api.nvim_create_user_command("PackClean", function(ev)
    if ev.args ~= "" then return vim.pack.del({ ev.args }, { force = true }) end
    local to_del = vim.tbl_filter(function(name) return not specs[name] end, vim.tbl_keys(installed))
    if #to_del > 0 then vim.pack.del(to_del, { force = true }) end
end, { nargs = "?", complete = function() return vim.tbl_keys(specs) end })
```

```lua
-- delay load plugins in init.lua
vim.defer_fn(function() require("pack").load({ "nvim-treesitter" }) end, 80)
```

Install `tree-sitter` cli through `mason.nvim` and use it in `nvim-treesitter` build

```lua
    {
        "mason-org/mason.nvim",
        build = function() require("pack").load({ "mason.nvim" }); vim.cmd.MasonUpdate() end,
        cmd = { "Mason", "MasonInstall" },
        config = function() require("mason").setup() end,
    },
    {
        "nvim-treesitter/nvim-treesitter",
        build = function()
            require("pack").load({ "mason.nvim" })
            require("mason-registry").refresh()
            if not require("mason-registry").is_installed("tree-sitter-cli") then
                local done = false
                require("mason-registry").get_package("tree-sitter-cli"):install():once("closed", function() done = true end)
                vim.wait(60000, function() return done end, 100)
            end
            require("pack").load({ "nvim-treesitter" })
            vim.cmd.TSUpdate()
        end,
    },
```
