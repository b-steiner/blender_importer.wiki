# blender_importer
(C) 2016 Bernhard Steiner [[License]]

Library for loading blender files

# Sample

Loading blender files is quiet simple:

    bdl::blender_importer::importer import;
    bdl::blender_importer::asset* asset = import.load("path_to_file");
    ....
    delete asset;

# History
**April 4th, 2017**: Updated to VisualStudio 2017. The last version for VisualStudio 2013/15 can be found in the vs_2013 branch.