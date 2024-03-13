On my journey of this project I think there are 3 core concepts that we need to focus
- [Data structure](https://www.geeksforgeeks.org/data-structures/) (we use [stack](https://www.geeksforgeeks.org/stack-data-structure/))
- Algorithm implementation
- Optimization

In my experiences I have been struggle about 2 weeks becuase just focus on 'What is the best sorting algorithm'. Then I realize the sorting algorithm that on the internet have limitation about 'time' and 'complexity' but our project a limitation is 'instruction'

We can't just copy method of each sorting algorithm for example swap 2 number we can do easily on normal data structure but not in 'stack' with 'specific instruction (pa, pb, rra)'

So have to understand what is characteristic of our picking algorithm and adapt it on our move instruction. Then optimize it by looking deeper what can we make way more effiency. **Feel free for use any algorithm in your own way !**

### Picking algorithm

On this project I choose [QuickSort](https://www.geeksforgeeks.org/quick-sort/). 
This [video](https://www.youtube.com/watch?v=WprjBK0p6rw) is very help full to visualize behavior of this algorithm.


| Advatage | Disadvange |
| :-------- | :------- |
| It is efficient on large data sets. | It is not a good choice for small data sets. |
| It is a divide algorithm that makes it easier to solve problems. | It is not a stable sort such as choosing not effiency pivot |

### Algorithm implementation
*inspired by this [article](https://medium.com/@ulysse.gerkens/push-swap-in-less-than-4200-operations-c292f034f6c0)*

**First of all, we have 4 stacks actually!**

If we see pattern of QuickSort it actually partition random number to the left if it less than pivot and go to the right if it greater than pivot, select new pivot and partition it over and over agian untill get sorted number.

Then 2 stack `a` and `b` maybe not enough becuase we need to partition it over and over again. And that why we have to look way use stack more effiency.

- becuase we have `rotate` instruction so we can assume we got 4 position `top_a`, `top_b`, `bottom_a`, `bottom_b`
<p align="left">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/stack_position.jpg" alt="logo" width="auto" height="500px" />
</p>

The key ideal is If we have `[3, 2, 5, 0, 1, 8, ...]` for random number and choose **2 pivot** not just only 1 pivot then we can split it to `min`, `mid`, `max`
```c
if (number less than pivot1)
    move to min_stack

else if (number between pivot1 and pivot2)
    move to mid_stack

else (number great than pivot2)
    move to max_stack
```

On my implementation I like the ideal of seperate random number by choosing pivot (center point) to little chunk by chunk

For example if we have [1, 7, 9, 3, 0, -2] If we choose `pivot = 3` then gonna get range by 

- Lowest than pivot : `-2, 0, 1`
- Greater than pivot : `7 9`

So we have `-2, 0, 1` `3` `7, 9` at first picking. As you can see the concept of seperating number by range is be little bit of sorting. That is the heart of  this algorithm becuase cut number chunk by chunk until we can get the size that we can sort it simple

### Nature of stack

On this project we have 2 stack called 'a' and 'b' 