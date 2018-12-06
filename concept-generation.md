
### Problem Definition
Design a cylinder-o-bot which print a multi-colour and single pattern on cylindrical objects which is easily operated by user, workpiece of 250ml of tin size and costs 5000/- the machine should rotate the workpiece while printing and alert the completion to user. 
 


### Use Cases
|__Sl.no.__|__Use Case__|__Sub-function__|
|----------|------------|----------------|
|1| User initiation | Switching on the machine, receive the power,ask for the pattern |
|2| Control system | Read the pattern, draw the pattern, display |
|3| Loading the resources | Sense the loaded material, if errors display, start for printing, complete the process |

### List the inputs, outputs of the system and represent black box model 
|__SL.NO__|__input__|__output__|
|---------|---------|----------|
|1| energy | energy |
|2| material | material |
|3| data | data |

: Write the glass box representation of the above system

![glass box](https://user-images.githubusercontent.com/42599109/49606464-7317b680-f9b9-11e8-8584-0dce5b930698.png)

|__function__|__mean1__|__mean2__|__mean3__|__mean4__|
|------------|---------|---------|---------|---------|
| printing the object | Marker and colour pens | paints | Printing pressers | Roller print process |
