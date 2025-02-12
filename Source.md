Pancham uses a configuration mapping to control the loading of a [Pandas Dataframe](https://pandas.pydata.org/docs/user_guide/dsintro.html#basics-dataframe). The expectation is that the source will be file but other sources could be used. 

## Excel

Excel files can be loaded as dataframes if they are using the `xlsx` format. The following configuration will load an Excel file:

```yaml
file_type: xlsx
file_path: my_dir/my_file.xlsx
sheet: my sheet
```

Files can be loaded with a relative or absolute path. If all of the files are in the same directory the `pancham.yml` file can be used to set the source directory.

```yaml
source:
   dir: /path/to/source/dir
```

### Multifile support

In some cases there will be too many files to load at once. The file path can be set as a list to load multiple files. 

```yaml
file_path:
 - my_dir/my_file1.xlsx
 - my_dir/my_file2.xlsx
 - my_dir/my_file3.xlsx
```

It is important to ensure the column headings are the same in each file. Each file will be loaded and merged to a single dataframe. The effect of this is that if there a lot of files performance might suffer as a lot of memory will be needed. The impact will depend on the files and the machine running it so you should monitor performance. 

To avoid this effect, split the files into their own configuration files. This will mean running multiple pipelines but it will limit the memory impact of each file.