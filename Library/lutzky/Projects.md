---
name: Library/lutzky/Projects
tags: meta/library
requires:
  - Date tools.md
---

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
  return (m[p] or "🤷") .. p
end

function libprojects.isSnoozed(p)
  return p.snooze_until ~= nil
    and p.snooze_until ~= ""
    and p.snooze_until > date.today()
end

function libprojects.formatRow(p)
  return {
    [""] = libprojects.fmtPriority(p.priority),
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
      [""] = libprojects.fmtPriority(p.priority),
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
      Created = markdown.link(p.name, p.created),
      ["First line"] = libprojects.firstLine(p.name)
    }
  ]]
end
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
