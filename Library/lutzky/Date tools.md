---
name: Library/lutzky/Date tools
tags: meta/library
---
These are useful for snoozing (but also other project-manage-y things).

# Countdown

SilverBullet was started ${dateTools.countdown("2022-02-16")}
The Year 2038 problem is ${dateTools.countdown("2038-01-19")}

# Date selector

Provided as `dateTools.selectDate()` and as `/date`.

# Implementation

```space-lua
dateTools = dateTools or {}

local DAY_SECONDS = 60 * 60 * 24

function nDaysFromNow(n, extraSpec)
  if extraSpec == nil then
    extraSpec = ""
  end
  return os.date("%Y-%m-%d" .. extraSpec, os.time() + DAY_SECONDS * n)
end

function dateTools.selectDate()
  local options = {}

  local metaOptions = {
    {"Today", 0},
    {"Tomorrow", 1},
    {"Day after tomorrow", 2},
    {"In one week", 7},
    {"In two weeks", 14},
  }

  for _, pair in ipairs(metaOptions) do
    local desc = pair[1]
    local n = pair[2]
    table.insert(options, {
      name = desc .. " (" .. nDaysFromNow(n) .. ")",
      value = nDaysFromNow(n)
    })
  end

  for n = 1,365 do
    local desc = nDaysFromNow(n, " (%A)")
    table.insert(options, {
      name = desc,
      value = nDaysFromNow(n)
    })
  end

  local result = editor.filterBox("Pick a date", options)
  return result
end

local function fmt(n)
    local w, d = math.floor(n / 7), n % 7
    local t = {}
    if w > 0 then t[#t + 1] = w .. (w == 1 and " week" or " weeks") end
    if d > 0 then t[#t + 1] = d .. (d == 1 and " day" or " days") end
    return table.concat(t, ", ")
end

function dateTools.countdown(str)
    local y, m, d = (str or ""):match("^(%d+)-(%d+)-(%d+)$")
    if not y then return "Invalid Date" end
    local target = os.time({ year = tonumber(y), month = tonumber(m), day = tonumber(d), hour = 0, min = 0, sec = 0 })
    local n = os.date("*t")
    local today = os.time({ year = n.year, month = n.month, day = n.day, hour = 0, min = 0, sec = 0 })
    local diff = math.floor((target - today) / 86400 + 0.5)
    if diff == 0 then
      return "Today!"
    elseif diff > 0 then
      return "in " .. fmt(math.abs(diff))
    else
      return fmt(math.abs(diff)) .. " ago"
    end
end

slashcommand.define {
  name = "Date",
  icon = "calendar",
  description = "Date selector",
  run = function()
    local result = dateTools.selectDate()
    if result then
      editor.insertAtCursor(result.value)
    end
  end
}
```