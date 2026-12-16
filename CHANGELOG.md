# QFXBeggar

## 1.0.29

- Fix "script ran too long" when taking the owned-item snapshot: scan the bags once per snapshot instead of once per watched item, and probe each slot with `C_Container.GetContainerItemID` before reading GUIDs.
- Support WoW Retail 12.1.7 (`120107`) only; earlier interface versions are no longer targeted.

## 1.0.28

- Support WoW Retail 12.1.7 while retaining 12.1.5 compatibility.
- Let the wishlist panel inherit the Encounter Journal's frame strata safely under the 12.1.7 API restrictions.

## 1.0.27

- Use Blizzard's per-class/per-specialization eligibility API for broad-use trinkets shared by tank, healer and damage specializations.
- Keep automatic whispers behind account chat restrictions, chat lockdown, Secret-value guards and safe item-link fallback.
- Target the current WoW Retail 12.1.5 interface and preserve all existing character settings.

## 1.0.26

- Support WoW 12.1.5 with the current wishlist and independent Mythic+/raid whisper rules.
- Respect account-level chat restrictions, chat lockdown and secret targets; preserve safe plain-text retry.
- Publish tagged releases automatically to GitHub and CurseForge project 1679863.
- Preserve existing character settings and standalone feature windows.
