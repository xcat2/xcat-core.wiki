# Test Design of configuration management (phase 1)

## 1 Basic parameter check in CLI

### 1.1 Option `h` and `help`

**[Test Case]** ``xcat_inventory_option_h``

**[Description]** This case is used to test ``xcat-inventory`` usage information

### 1.2 Option `V`

**[Test Case]** ``xcat_inventory_option_V``

**[Description]** This case is used to test `xcat-inventory` option `V` which used to get version information

### 1.3 Option `t`

**[Test Case]** ``xcat_inventory_export_option_t_invalid_type``

**[Description]** This case is used to test `xcat-inventory` `export` subcommand to handle invalid type for option `t`.This is a error injection test.


**[Test Case]** ``xcat_inventory_import_option_t_invalid_type``

**[Description]**  This case is used to test `xcat-inventory` `import` subcommand to handle invalid type for option `t`.This is a error injection test.

### 1.4 Option `format`
**[Test Case]** ``xcat_inventory_export_option_format_invalid_type``

**[Description]** This case is used to test `xcat-inventory` `export` subcommand to handle invalid type for option `format`. This is a error injection test.

### 1.5 Option `f`
**[Test Case]** ``xcat_inventory_export_option_f_invalid_file``

**[Description]** This case is used to test `xcat-inventory` `export` subcommand to handle invalid file for option `f`. This is a error injection test.

**[Test Case]** ``xcat_inventory_import_option_f_invalid_file``

**[Description]** This case is used to test `xcat-inventory` `import` subcommand to handle invalid file for option `f`. This is a error injection test.

### 1.6 Miss Option 

**[Test Case]** ``xcat_inventory_import_miss_option``

**[Description]** This case is used to test `xcat-inventory` `import` subcommand to handle missing `-t` or `-o` option. This is a error injection test.
