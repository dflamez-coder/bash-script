#!/bin/sh

echo "Enter a number"
read Num
g=$Num

# Store the sum of
# digits
s=0

# Use while loop to
# calculate the sum
# of all digits
while [ $Num -gt 0 ]
do
    # get Remainder
    k=$(( $Num % 10 ))

    # get next digit
    Num=$(( $Num / 10 ))

    # calculate sum of
    # digit
    s=$(( $s + $k ))
done

echo "Sum of digits of $g is : $s"
