### Class name

Classes must be CamelCase formatted. For specific package suffixes read the [Architecture of directories](https://github.com/LateralView/android-lateral-skeleton/wiki/Architecture-of-directories) page. 

### Attributes members of a class

This attributes must begin with letter ‘m’ and then the representative name in camelcase.

_e.g. mEmailEditText_

Static final attributes must be in upper case underscores separated.

_e.g. PARAM_USER_NAME_

### Drawable file

type_name

_e.g. shape_circle_indicator_unselected.xml_

### Drawable asset for different resolutions

ic_name

_e.g. ic_star_

### Layout file name

* For activities:

  activity_name

  _e.g. activity_main_

* For fragments:

  fragment_name

  _e.g. fragment_sign_in_

* For list view items:

  item_name

  _e.g. item_user_

* For layouts that will be included in different files:

  layout_name

  _e.g. layout_banner_

* For components that will be included in different files:

  componentname

  _e.g. tool_bar_

### Layout component id

context_layoutname_description_viewtype

(_viewtype_ name must be formatted with the lateral standard attached at the bottom of this page)

_e.g. activity_login_password_et_

### String name

context_description

_e.g. activity_login_password_hint_

### Color name

colorname_number

_e.g. red_1_

Colors related to the app style will be named as _primary_, _primary_light_, _primary_dark_

### Dimen name

context_viewtype_description

Description refers to the property e.g. margin, padding, height, width, etc.

_e.g. activity_list_item_padding_top_

### Style name

The style name must be a simple description with CamelCase.

_e.g. FacebookButton_

### Lateral Standard for view type classes

* TextView: tv
* EditText: et
* ImageView: iv
* Switch: sw
* ListView: lv
* RecyclerView: rv
* FloatingActionButton: fab
* Button: bt
* Checkbox: cb
* RadioButton: rb
* RadioGroup: rg
* TableLayout: tl
* TableRow: tr
* RelativeLayout: rl
* LinearLayout: ll
* GridLayout: gl
* ScrollView: sv
* NestedScrollView: nsv