For networked entities, add `inst.entity:AddNetwork()` and 
```lua
inst.entity:SetPristine()

if not TheWorld.ismastersim then
    return inst
end
```

For inventory items, change `MakeInventoryFloatable` to `PorkLandMakeInventoryFloatable`