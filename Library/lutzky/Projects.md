---
name: Library/lutzky/Projects
tags: meta/library
requires:
  - Date tools.md
---

```space-lua
-- boot: true
actionButton.define {
  icon = "clock",
  command = "Project: Snooze",
  description = "Snooze",
}
tag.define {
  name = "project",
  schema = {
    type = "object",
    properties = {
      status = schema.enum {"Active", "Ready", "Done", "Decided no", "Blocked"},
      priority = schema.enum {"P0", "P1", "P2", "P3", "P4"},
      snooze_until = schema.date(),
      blocked_by = schema.ref(),
    },
    required = {"priority", "status"},
  },
}
```

# Code for main project list

```space-lua
libprojects = libprojects or {}

function libprojects.listTagify(fullTags, dropTags)
  dropTags = dropTags or {}
  
  if not fullTags then
    return ""
  end

  local tags = {}
  for _, tag in ipairs(fullTags) do
    if not table.includes(dropTags, tag) then
      table.insert(tags, tag)
    end
  end

  if #tags == 0 then
    return ""
  end

  return '#' .. table.concat(tags, ' #')
end

command.define {
  name = "Projects: Open Dashboard",
  run = function()
    editor.navigate("projects:dashboard")
  end
}

function libprojects.fmtPriority(p)
  local m = { P0 = "🟥", P1 = "🟨", P2 = "🟩"}
  return "<small class='col-narrow'>" .. (m[p] or "🤷") .. p .. "</small>"
end

function libprojects.isSnoozed(p)
  return p.snooze_until ~= nil
    and p.snooze_until ~= ""
    and p.snooze_until > date.today()
end

function libprojects.formatRow(p)
  return {
    ["<span class='col-narrow'></span>"] = libprojects.fmtPriority(p.priority),
    Project = "[[" .. p.name .. "]]",
    Tags = libprojects.listTagify(p.tags, {"project"}),
  }
end

function libprojects.doQuery(filterFn)
  return query[[
    from p = index.pages("project")
    where filterFn(p)
    order by p.priority
    select libprojects.formatRow(p)
  ]]
end

function libprojects.active()
  return libprojects.doQuery(function(p)
    return p.status == "Active" and
      not libprojects.isSnoozed(p)
  end)
end

function libprojects.ready()
  return libprojects.doQuery(function(p)
    return p.status == "Ready"
  end)
end

function libprojects.blocked()
  return libprojects.doQuery(function(p)
    return p.status == "Blocked"
  end)
end

function libprojects.reminders()
  return libprojects.doQuery(function(p)
    return p.status == "Active" and
      libprojects.isReminder(p)
  end)
end

function libprojects.snoozed()
  return query[[
    from p = index.pages("project")
    where p.status == "Active" and
      libprojects.isSnoozed(p) and
      not libprojects.isReminder(p)
    order by p.snooze_until, p.priority
    select {
      ["<span class='col-narrow'></span>"] = libprojects.fmtPriority(p.priority),
      Project = "[[" .. p.name .. "]]",
      ["Snoozed until"] = p.snooze_until,
      Tags = libprojects.listTagify(p.tags),
    }
  ]]
end

libprojects.fullDashboard = template.new[==[
## Active
${libprojects.active()}

## Snoozed
${libprojects.snoozed()}

## Ready
${libprojects.ready()}

## Blocked
${libprojects.blocked()}

## Reminders
${libprojects.reminders()}
]==]

virtualPage.define {
  pattern = "projects:dashboard",
  run = function()
    return libprojects.fullDashboard()
  end
}

function libprojects.list_priority_string(priority)
  if priority == nil then
    return "🤷"
  end
  local priority_icon = ({
    ["P0"]="🟥",
    ["P1"]="🟨",
    ["P2"]="🟩",
  })[priority] or "🤷"
  return priority_icon .. "<code>" .. priority .. "</code>"
end

function libprojects.isReminder(project)
  return table.includes(project.tags, "reminder")
end

function libprojects.firstLine(pageName)
  return string.split(space.readPage(pageName), "\n")[1]
end

function libprojects.inboxNotes()
  return query[[
    from p = index.subPages("Inbox")
    select {
      ["<span class='col-narrow'>Created</span>"] = "<small class='col-narrow'>" .. markdown.link(p.name, p.created) .. "</small>",
      ["First line"] = libprojects.firstLine(p.name)
    }
  ]]
end
```

```space-style
table:has(.col-narrow) {
  table-layout: auto;
  width: 100%;
}
th:has(.col-narrow),
td:has(.col-narrow) {
  width: 1%;
  white-space: nowrap;
}
```

# Snoozing
```space-lua
command.define {
  name = "Project: Snooze",
  run = function()
    local page_name = editor.getCurrentPage()
  
    if not string.match(page_name, "^Projects/") then
      editor.flashNotification("Not snoozing a non-projects page")
      return
    end

    target = dateTools.selectDate()
    if target == nil then
      return
    end
    
    local current_text = editor.getText()
    local updated_text = index.patchFrontmatter(current_text, {
      {
        op = "set-key",
        path = "snooze_until",
        value = target.value,
      }
    })
    editor.setText(updated_text)
  end,
}
```

# Blocker display
```space-lua
local function normalizeRef(ref)
  if type(ref) ~= "string" then return nil end
  return ref:gsub("^%[%[", ""):gsub("%]%]$", ""):gsub("|.*$", "")
end

local function isBlockedBy(project, targetName)
  local b = project.blocked_by
  if not b then return false end
  if type(b) == "string" then
    return normalizeRef(b) == targetName
  elseif type(b) == "table" then
    for _, v in ipairs(b) do
      if normalizeRef(v) == targetName then
        return true
      end
    end
  end
  return false
end

event.listen {
  name = "hooks:renderTopWidgets",
  run = function()
    local meta = editor.getCurrentPageMeta()
    if not meta or not meta.name then return end

    local projects = query[[from index.tag "project"]]
    local blocking = {}
    for _, p in ipairs(projects) do
      if p.name ~= meta.name and isBlockedBy(p, meta.name) then
        table.insert(blocking, "[[" .. p.name .. "]]")
      end
    end

    if #blocking == 0 then return end

    return widget.new {
      markdown = '<span class="sb-project-blocker"></span>**Blocking:** ' .. table.concat(blocking, ", "),
      display = "block"
    }
  end
}
```

```space-style
#sb-main .cm-editor .sb-lua-top-widget:has(.sb-project-blocker) {
  --admonition-color: var(--tone-warning, var(--ui-accent-color));
  display: block;
  box-sizing: border-box;
  border: 1px solid color-mix(in srgb, var(--admonition-color) 35%, transparent);
  border-left: 4px solid var(--admonition-color);
  border-radius: 8px;
  background: color-mix(in srgb, var(--admonition-color) 10%, transparent);
  min-height: 0;
  font-size: 0.9em;
}

#sb-main .cm-editor .sb-lua-top-widget:has(.sb-project-blocker) .content {
  padding: 10px 14px;
}

#sb-main .cm-editor .sb-lua-top-widget:has(.sb-project-blocker) strong {
  color: var(--admonition-color);
}
```