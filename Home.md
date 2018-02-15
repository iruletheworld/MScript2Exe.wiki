# The command
mcc -m [Matlab scripts, i.e., *.m] -a [files to be archived with, e.g., *.txt, *.mat] -o [output filename]

# Call Matlab from cmd to run the script then exit
matlab -nodisplay -nosplash -nodesktop -r "run('[script path]');exit;"
