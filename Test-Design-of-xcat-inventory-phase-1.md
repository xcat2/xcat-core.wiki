# Test Design of configuration management (phase 1)

## 1 Basic parameter check in CLI

### 1.1 option `h` and `help`





**[Purpose]** This case is used to test xcat-inventory usage information

**[Related test case name]** ``xcat_inventory_option_h``


start:xcat_inventory_option_V
start:xcat_inventory_export_option_t_invalid_type
start:xcat_inventory_export_option_format_invalid_type
start:xcat_inventory_export_option_f_invalid_file
start:xcat_inventory_import_option_f_invalid_file
start:xcat_inventory_import_option_t_invalid_type
#start:xcat_inventory_import_miss_option