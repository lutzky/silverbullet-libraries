---
description: Dynamically recolors SilverBullet's favicon to match config.get("accentColor") (or uses config.get("favicon") if set).
tags: meta/library
name: Library/lutzky/Accent Favicon
---
Dynamically tints SilverBullet’s favicon to match `config.get("accentColor")` (or overrides it with `config.get("favicon")` if configured).

* Run command **Favicon: Apply Accent Color** to re-apply manually after changing your accent color.
* Runs automatically on `editor:init` and when this library reloads.

# Preview

${accentFavicon and accentFavicon.preview and accentFavicon.preview() or "Reload to preview"}

```space-lua
-- priority: -10
accentFavicon = accentFavicon or {}

-- SilverBullet's bundled logo PNG has its colored region tightly clustered
-- around hue 197°–210° (median ~204°) while the bullet itself is neutral grey.
local BASE_HUE = 204
local BASE_SAT = 0.65

local function parseCssColor(cssColor)
  local canvas = js.window.document.createElement("canvas")
  canvas.width = 1
  canvas.height = 1
  local ctx = canvas.getContext("2d")
  ctx.fillStyle = "#000000"
  ctx.fillStyle = cssColor
  ctx.fillRect(0, 0, 1, 1)
  local d = ctx.getImageData(0, 0, 1, 1).data
  return d[1] / 255, d[2] / 255, d[3] / 255
end

local function rgbToHsl(r, g, b)
  local max = math.max(r, g, b)
  local min = math.min(r, g, b)
  local l = (max + min) / 2
  local d = max - min
  if d == 0 then
    return 0, 0, l
  end
  local s = l > 0.5 and (d / (2 - max - min)) or (d / (max + min))
  local h
  if max == r then
    h = ((g - b) / d + (g < b and 6 or 0)) * 60
  elseif max == g then
    h = ((b - r) / d + 2) * 60
  else
    h = ((r - g) / d + 4) * 60
  end
  return h, s, l
end

local function getBaseSvg()
  if accentFavicon._baseSvg then
    return accentFavicon._baseSvg
  end
  local resp = js.window.fetch(".client/favicon.svg")
  if not resp or not resp.ok then
    return nil
  end
  local text = resp.text()
  accentFavicon._baseSvg = text
  return text
end

function accentFavicon.buildDataUrl(color)
  local baseSvg = getBaseSvg()
  if not baseSvg then
    return nil
  end
  local r, g, b = parseCssColor(color)
  local h, s, _ = rgbToHsl(r, g, b)
  local hueDelta = (h - BASE_HUE) % 360
  local satRatio = math.max(0, math.min(1.6, s / BASE_SAT))

  local filterDefs = string.format(
    '<defs><filter id="sb-accent">'
      .. '<feColorMatrix type="hueRotate" values="%.1f"/>'
      .. '<feColorMatrix type="saturate" values="%.2f"/>'
      .. '</filter></defs>',
    hueDelta,
    satRatio
  )

  local tinted = baseSvg:gsub("<image ", filterDefs .. '<image filter="url(#sb-accent)" ', 1)
  return "data:image/svg+xml;charset=utf-8," .. js.window.encodeURIComponent(tinted)
end

local function setDocumentIcon(href, mimeType)
  local doc = js.window.document
  local head = doc.head
  if not head then
    return
  end
  -- Remove all existing icon links so browsers don't fall back to favicon-96x96.png or favicon.ico
  local existing = head.querySelectorAll('link[rel="icon"], link[rel="shortcut icon"]')
  if existing then
    for i = (existing.length or 0) - 1, 0, -1 do
      local el = existing.item(i)
      if el then
        el.remove()
      end
    end
  end
  local link = doc.createElement("link")
  link.setAttribute("rel", "icon")
  if mimeType then
    link.setAttribute("type", mimeType)
  end
  link.setAttribute("href", href)
  head.appendChild(link)
end

function accentFavicon.apply(overrideColor)
  if not (js and js.window and js.window.document) then
    return false
  end

  local customIcon = config.get("favicon")
  if not overrideColor and customIcon and customIcon ~= "" then
    local href = customIcon
    if not href:match("^https?://") and not href:match("^data:") and not href:match("^/") then
      href = "/.fs/" .. href
    end
    local mime = href:match("%.svg$") and "image/svg+xml" or nil
    setDocumentIcon(href, mime)
    return true
  end

  local color = overrideColor or config.get("accentColor")
  if not color or color == "" then
    return false
  end

  local dataUrl = accentFavicon.buildDataUrl(color)
  if not dataUrl then
    return false
  end
  setDocumentIcon(dataUrl, "image/svg+xml")
  return true
end

function accentFavicon.preview()
  local color = config.get("accentColor") or "(none)"
  local url = (color ~= "(none)") and accentFavicon.buildDataUrl(color) or ".client/favicon.svg"
  return widget.htmlBlock(string.format(
    '<div style="display:flex;align-items:center;gap:12px;padding:8px 0;">'
      .. '<img src="%s" width="48" height="48" alt="Tinted favicon" style="border-radius:8px;"/>'
      .. '<img src="%s" width="16" height="16" alt="Tab size" />'
      .. '<span>Accent color: <code>%s</code></span>'
      .. '</div>',
    url, url, color
  ))
end

command.define {
  name = "Favicon: Apply Accent Color",
  run = function()
    if accentFavicon.apply() then
      editor.flashNotification("Applied accent color favicon (" .. tostring(config.get("accentColor")) .. ")")
    else
      editor.flashNotification("No accentColor or favicon configured")
    end
  end,
}

event.listen {
  name = "editor:init",
  run = function()
    accentFavicon.apply()
  end,
}

-- Apply immediately on load / System: Reload
accentFavicon.apply()
```
