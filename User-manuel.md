# Pb tree view version (3.0) beta 8

## Usage licence
creative commons **CC-BY-NC-ND**

## Classes

### Tree
* [Constructor](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree-Constructor)
* Getters
    * [getImageWidht()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree----getImageWidht)
    * [getImageHeight()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--getImageHeight)
    * [getlineHeight()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--getlineHeight)
    * [getButtonWidth()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--getButtonWidth)
    * [getButtonHeight()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--getButtonHeight)
* Setters
    * [setImageWidht(width)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree---setImageWidht)
    * [setImageHeight(height)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setImageHeight)
    * [setlineHeight(height)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setlineHeight)
    * [setButtonWidth(width)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--setButtonWidth)
    * [setButtonHeight(height)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--setButtonHeight)
    * [setColors(back,front,line)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setColors)
    * [setSelectedColors(back,front)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setSelectedColors)
    * [setTolltipColors(back,front)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setTolltipColors)
    * [setExpandedIcons(expanded,collapsed)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setExpandedIcons)
    * [setCheckedIcons(checked,unChecked)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setCheckedIcons)
* Public methods
    * [addChild(item)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--addChild)
    * [setSelectedCallback(callback)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--setSelectedCallback)
    * [removeItem(item)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--removeItem)
    * [build()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--build)
    * [free()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--free)
    * [freeChildren()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Tree--freeChildren)

### Item
* [Constructor](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--Contructor)
* Getters
    * [getTitle.s()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--getTitle)
    * [getImage()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--getImage)
    * [hasCheckBox.b()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--hasCheckBox)
    * [isExpanded.b()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--isExpanded)
* Setters
    * [setTitle(title.s)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--setTitle)
    * [setImage(image)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--setImage)
    * [setCheckBox(state.b)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--setCheckBox)
    * [setExpanded(state.b)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--setExpanded)
* Public methods
    * [addChild(item)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--addChild)
    * [setData(value.l)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--setData)
    * [getData()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--getData)
    * [setSelectedCallback(callback)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--setSelectedCallback)
    * [addButton(button)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--addButton)
    * [free()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--free)
    * [freeChildren()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--freeChildren)
    * [enableDragEvent(target)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Item--enableDragEvent)
### Button
* [Contructor](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--Constructor)
* Getters
    * [getImage()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--getImage)
    * [getToolTip.s()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--getToolTip)
    * [getCallback()](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--getCallback)
* Setters
    * [setImage(image)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--setImage)
    * [setToolTip(text.s)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--setToolTip)
    * [setCallback(callback)](https://github.com/microdevweb/PB_TREE_VIEW_3.0/wiki/Button--setCallback)
