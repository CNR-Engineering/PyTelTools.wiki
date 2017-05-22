# Interface

[[https://github.com/CNR-Engineering/TelTools_media/blob/master/gui/Extract_variables_input.png|alt=Extract variables input]]

* <a href="File formats#Serafin">load 2D Serafin file</a> (1)
* drag and drop **variables** (2). Variables appears on different colors: 
    * _white_ = initial variables in input file
    * _yellow_ = computable variables
    * _green_ = computed friction velocity (US) from friction coefficient (W) and friction law (among Manning, Chézy and 
Nikuradse)
    * blue = computed Rouse numbers
* select **time frames** with one the following methods: 
    * automatic = select frames within a range and at a given frequency
    * manual = specify a subset of arbitrary frames
* <a href="File formats#Serafin">write 2D Serafin file</a>

# Computable variables
Computable variables are presented with their equation in a [[separate document (PDF)|https://github.com/CNR-Engineering/TelTools_media/blob/master/latex/equations.pdf]].
Abbreviations used in the document are described in [[notations of variables|Notations of variables]].