# Editing the Genome File
## **Editing the genome file**
- Open the genome file (`src/evo/static_genome.py`) using a text editor or IDE.
- Navigate to the end of the data present under the `"blueprint"` key, which contains all of the existing cortical area definitions, and enter the data defining the new cortical area (it will likely be easier to copy a single existing cortical area definition in the genome, paste it at the end of the file and update the values accordingly).
- Give the cortical area a unique name.
- Enter a group ID (`...-_group-...` - typically `"IPU"` if defining an area for processing input data, `"Memory"` when defining a memory area, etc.).
- Specify a number (integer) of neurons that will populate the cortical area (`..._n_cnt_...`). Note that sparsely populated cortical areas will likely result in diminished neuronal activity.
- If the cortical area being created is connected to other areas, ensure that it is mapped (`...-dstmap-...`) to the destination area using appropriate synaptogenesis rules.
- Specify geometric boundaries (`...-geo_...`) and block boundaries (`...-___bb...`) for the cortical area based on the type/structure of input data.
- The other keys in the cortical area (not mentioned above) can be left as-is with existing values (assuming the user copied an existing cortical area to use as a template).
- Save the genome file.



## **Troubleshooting issues**

After adding the desired data to the genome file, users should confirm that FEAGI is able to create the new cortical area(s). Navigate to the `src/` directory in `feagi/` and run `python3 main.py` to begin FEAGI execution. During FEAGI initialization, a list of cortical areas loaded from the genome are displayed in the terminal output. Ensure that the newly-added cortical areas are present in this list.    

If newly-created cortical areas are not present in the output of FEAGI initialization or users encounter other runtime errors following genome modification, consider the following:    

- **Genome file**
  - Were changes made to the correct genome file? Users should add new cortical areas to `src/evo/static_genome.py`.
- **Genome file syntax**
  - Did the changes made to the genome file introduce syntax errors? Ensure that all new cortical areas are added under the `"blueprint"` key and indented to the appropriate levels. All opening brackets ( `{`, `(`, `[` ) should have a corresponding closing bracket ( `}`, `)`, `]` ), commas ( `,` ) must separate each key-value pair and no values should be empty/blank.



# Setting your own default genome in FEAGI
 The default selected Genome is is an example `static_genome.py`, located in *feagi/src/evo/*. FEAGI defines which genome to be used at line 72 of `feagi.yml` in *feagi/docker/*.  
