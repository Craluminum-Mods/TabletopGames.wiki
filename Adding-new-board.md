Create json file of your board, then add folllowing classes:
```json
"class": "TabletopGames.BlockBoard",
"entityClass": "TabletopGames.Board"
```
In `entityBehaviors: [ ]` (add one if there is none), add the following behavior:
```jsonc
{ "name": "TabletopGames.BoardInteractions" },
{ "name": "TabletopGames.BoardPreviewRenderer" } // adds 3D preview for held piece
```
If your board needs extra non-interactable selection, add the following behavior to `entityBehaviors`:
```jsonc
{
    "name": "TabletopGames.BoardSelection",
    "properties": {
        "extraSelectionBoxes": {
            "*": [
                // like selectionBoxes you get from .bsedit
            ]
        }
    }
}
```
In `behaviors: [ ]` (add one if there is none), add the following behaviors:
```json
{ "name": "BlockEntityInteract" },
{
    "name": "TabletopGames.BoardTags",
    "properties": {
        "tabletopTags": { }
    }
},
{
    "name": "TabletopGames.BoardData",
    "properties": {
        "boardData": { }
    }
}
```