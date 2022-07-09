# Legacy backports

Notes on how I back ported modern (bfa, shadowlands, classic, tbc) to legacy (3.3.5a) client

Thanks to Wow Addons; discord #legacy for the help

- Get corresponding `BugSack` to debug https://www.curseforge.com/wow/addons/bug-grabber/files/436826 and https://www.curseforge.com/wow/addons/bugsack/files/437907


- In the toc you need to use
  - `## Interface: 30300`
  - backslash (`\`) and not forward slash (`/`) as directory seperator, eg. `MoLib\MoLib.lua`

- You need to fully restart the client for most change of addon, toc etc (no dynamic reload)

- `GetPhysicalScreenSize`: https://github.com/bkader/Compat-WotLK/blob/main/Compat/elements/screen.lua#L9-L12

- `texture:SetColorTexture` -> `texture:SetTexture` (see MolibUI.lua ML:Frame for a way to have this fixed)

- `C_Timer` -> https://github.com/bkader/Compat-WotLK/blob/main/Compat/elements/timer.lua  (use OnUpdate as replacement...)

- button don't have a `Text` fontstring: Try giving the buttons a global name and using `_G[c:GetName().."Text"]`

- missing `slider:SetStepsPerPage` : don't call it. and for Text/Low/High of sliders:

```lua
    local name= nil
    if addon.isLegacy then
      name = "MoLib" .. self.name .. "Slider".. tostring(addon:NextId())
    end
    local s = CreateFrame("Slider", name, self, "OptionsSliderTemplate")
    if s.Text == nil then
      s.Text = _G[name.."Text"]
      s.Low = _G[name.."Low"]
      s.High = _G[name.."High"]
    end
```

- `GetNumGroupMembers()` `Compat.IsInRaid() and GetNumRaidMembers() or GetNumPartyMembers()`

- `C_ChatInfo` doesn't exist

- no `UnitFullName`: use `UnitName` and `GetRealmName` for "player" realm

- no `SetMaxLines` on font string -> ignore

- no `CreateLine`

