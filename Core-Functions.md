From liquidchurch-functionality.php:
* lc_func_autoload_classes = Autoloads files with classes when needed.
* LiquidChurch_Functionality Class
  - __construct
  - get_instance = Gets or returns an instance of this class.
  - include_file = Include a file from the includes directory.
  - dir = Plugin's directory
  - url = Plugin's URL
  - get_plugin_settings_options
  - hooks
  - _activate = Flushes rewrite rules on plugin activation.
  - _deactivate
  - init
  - check_requirements = Does the plugin meet requirements? If not, disable.
  - meets_requirements = Check that all plugin requirements are met.
  - plugin_classes = Attach other plugin classes to the base plugin class.
  - deactivate_me = Deactivates this plugin, hook this function on admin_init.
  - requirements_not_met_notice
  - __get
  - lc_func = Grabs the LiquidChurch_Functionality object and returns it.
* includes\class-metaboxes.php = LCF_Metaboxes Class
  - _construct
  - hooks
  - add_metabox
  - get_disp_name_fld_option
  - get_lng_fld_option
  - enqueu_box_js
  - meta_addtnl_type_text_number
