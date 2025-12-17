# Linux-Commands
A list of commonly used linux commands

cat > filename	cat > file1	> called redirect
ctrl + d	quit from cat command	
cat file1	display file content	
cat >> filename	add content to the exisitng file	>> double redirect
cat file1 file2 > file3	file 3 contains all the content of the file1 and file2	concatenate
cat file1 > file2	file2 content will be over wriiten by file1 content 	copy
tac file3	content will be displayed in upside down/ reverse format	
touch -a file1		depricated
stat filename	shows access, modify and change time 	
touch file{20..25}	file20, file21, file22, file23, file24, file25 will be created	
vi filename	once the file name is created click on “i” key and insert the data, after inserting data press “escape” key and press “:wq“ to save and quit.	using vi editor
nano filename	after creating file, insert data and then press “control X” and press “Y” and press “Enter”	using nano editor
mkdir d1	creating a directory d1	
mkdir -p d1/d2/d3	directory “d1” will have directory “d2” and directory “d2” will have directory “d3”	Nested Directories
cd dira/dirb/dirc	directly moving to dirc	
ls	list all the files and directories	
ls -a	to check hidden files and directory	
ls -l	shows file name, type, date and time of creation.	long list
ls -lt	lists recently created files and directories	ls -ll (alternate option)
ls -ltr	lists recently created files and directories upside down	
touch .file name	to create a hidden file	no space after dot
mkdir .directory name	to create a hidden directory	no space after dot
	directory starts with d, and file starts with - (hypen)	
cp	copy command (copy contents from source file to destination file)	
cp file1 file2	copying contents of file1 to file2	
mv file1 file2	moving the entire file1 to file2, 	we will not have file1, we only have file2
mv dir1 dir2	moving dir1 to dir2	we will not have dir1, we only have dir2
mv file1 dir1	moving file1 to dir1	
rmdir dirname	can remove directory only if its empty	
rm -rf dirname	we have file inside a directly or some content, then we must use rm -rf	remove directly -recursively forcefully
rm -rf *		
history	shows command history	
chmod -R 777 d1	to change the permission of the directory	
chmod 777 f1	to change the permission of the file	
du -sh	how much disk space the current directory or file is using.	du - disk usage, s - summary, h - human readable (KB, MB, GB) 
df -h	how full is my disk space. total disk space, used disk space, available disk space, usage % of filesystems	df - disk free, h-human readable
free -m	How much RAM is being used. It shows total, used, free, cached, available RAM usage	free - memory usage, -m shows values in mb.
echo “good evening” > f1	inserting/writing data into the file f1	
echo -e “good evening \t welcome” > f1	printing/adding/inserting multiple statements	-e ver important 
FIND	FIND	FIND
find . -type f -iname file1	finding the file in the current directory	. stands for current directory, -type f stands for file type, iname stands for case-insensitive
find . -type d -iname file1	finding the directory in the current directory	-type d stands for directory
find . -type f -mtime -90	finding those files which were created 90 days ago, finding in days	file timestamp concept, -mtime stands for file modification time
find . -type f -mmin -10	finding in minutes	-mmin: in minutes
90, -90, +90	exactly 90 days ago, less than 90 days ago, more than 90 days ago	
find . -type f -atime 90	finding how many times, file was accessed 90 days ago	-atime: access time 
		
