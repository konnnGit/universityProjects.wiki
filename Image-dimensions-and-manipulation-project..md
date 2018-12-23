The main function of the project is 

`function dirLoop(){ 		
	 	 count=0	
		for filename in $1/*.jpg; do
			if [  -e $filename ];then							
		count=$(($count+1))
 		width=$(magick identify  -format  "%w"  $filename)
 		height=$(identify  -format  "%h"  $filename)
 		#echo filename $filename :
 		#echo the width is $width
 		#echo the height is $height 
 		if   [ $width -lt $2 ]; then 
 			echo  $filename : " width is $width px (reference is $referenceDimention)" >> /home/konnn/imageResults			
  			elif   [ $height -lt $2 ]; then 
 			echo  $filename :" height is $height px (reference is $referenceDimention)" >> /home/konnn/imageResults
 			fi
 	    else echo NO FILES IN $1 
 	    break
 	    fi
 	done
 	#return $count
	}`