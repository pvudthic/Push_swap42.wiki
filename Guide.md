On my journey of this project I think there are 3 core concepts that we need to focus
- [Data structure](https://www.geeksforgeeks.org/data-structures/) (we use [stack](https://www.geeksforgeeks.org/stack-data-structure/))
- Algorithm implementation
- Optimization

In my experiences I have been struggle about 2 weeks becuase just focus on 'What is the best sorting algorithm'. Then I realize the sorting algorithm that on the internet have limitation about 'time' and 'complexity' but our project a limitation is 'instruction'

We can't just copy method of each sorting algorithm for example swap 2 number we can do easily on normal data structure but not in 'stack' with 'specific instruction (pa, pb, rra)'

<p align="left">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/intro.png" alt="logo" width="auto" height="300px" />
</p>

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

**> First of all, we have 4 stacks actually!**

- Becuase we have `rotate` instruction so we can assume we got 4 position on 2 stack `top_a`, `top_b`, `bottom_a`, `bottom_b`. This should be useful in term of number of memory we have.

<p align="left">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/stack_position.jpg" alt="logo" width="auto" height="400px" />
</p>

**> Sort pattern**

If we see pattern of QuickSort it actually partition random number. For example if we have `[1, 7, 9, 3, 0, -2]` If we choose `pivot = 3` then gonna get range by 

- Lowest than pivot : `1, 0, -2`
- Greater than pivot : `7 9`

So we have `1, 0, -2` `3` `7, 9` at first picking. As you can see we can assume the seperating number by range `min`, `mid`, `max`
```c
if (number less than pivot)
    move to min_rage

else if (number == pivot)
    move to mid_rage

else (number great than pivot2)
    move to max_rage
```
- `min_rage`: [1, 0, -2] `mid_rage`: [3] `max_rage`: [7, 9]

Then we apply same idea to each separated stacks. 

- [1, 0, -2] : pivot = 0
    - `min_rage`: [-2] `mid_rage`: [0] `max_rage`: [1]
- [3] : already sorted
- [7 ,9] : alread sorted
- concatenate all chunk : `-2, 0, 1, 3, 7 ,9` 

finally all numbers will get sorted !

**> Combine together**

*stack image credit by: [visualizer](https://github.com/Niimphu/push_swap_visualiser)*

In large random number will use previous sort pattern combine with position in stack to make more effiency.
- Use **base case** for quickly sort as soon as partition until size equal to 3 number

  - such as `[1, 0, -2]` no need to partition anymore just simple sort it

- Instead of use 1 pivot I use 2 for reduce size of each range stack becuase of every time we get to low size of chunk as soon ass posible we can get number of sorted quicker.

**> Partition parttern**

Becuase we use 2 pivot and then split it to 3 chunk then partition position has to depend on each parent position of partition. 

| Partition from | to max_range | to mid_rage | to min_rage |
| :-------- | :------- | :------------------------- | :------------------------- |
| top_a | bottom_b | top_b | bottom_b |
| top_b | top_a | bottom_a | bottom_b |
| bottom_a | top_a | top_a | bottom_b |
| bottom_b | top_a | bottom_b | top_b |

Move number that greater than pv2 to top_a as soon as possible

<p align="left">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/sp1.png" alt="pivot_stack" width="auto" height="250px" />
</p>

- partition stack with 2 pivot to this

<p align="left">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/sp2.png" alt="pivot_stack" width="auto" height="250px" />
</p>

### Observing our algorithm

**Goal is** try to sort max number first then mid and min because it more simple to stack up with our data structure.

- First random number on stack a and then we try to sort it with first partition. We get `max_rage` `mid_rage` `min_rage` 

<p align="center">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/r1.png" alt="pivot_stack" width="auto" height="300px" />
</p>
<p align="center">left stack_a, right stack_b</p>

- Then we focus on sort `max_range` then partition it again. Partition over and over again until we find base case

<p align="center">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/r2.png" alt="pivot_stack" width="auto" height="300px" />
</p>
<p align="center">as you can see first of `max_rage` partition and get new `max_rage` stack up on another unsorted data</p>

<p align="center">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/r3.png" alt="pivot_stack" width="auto" height="300px" />
</p>
<p align="center">found base case then sort and sorted number stack up at top of a</p>

- `max_rage` Has been sorted already then we focus on sort mid_range with same pattern.

<p align="center">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/r4.png" alt="pivot_stack" width="auto" height="300px" />
</p>

- Again with `min_rage` use same pattern partition until find base case.

<p align="center">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/r5.png" alt="pivot_stack" width="auto" height="300px" />
</p>

**Finally** get finish with all sorted number.

<p align="center">
  <img src="https://github.com/pvudthic/Push_swap42/blob/main/assets/r6.png" alt="pivot_stack" width="auto" height="500px" />
</p>

### Optimization

To make less instruction is very challenge and fun. This part is about try and error. You will dig deeper of what part of your algorithm that use waste instruction. For example

**Problem I found**
- Every time we partition we waste of instruction
  - try to expand size of base case for sort chunk effiency
  - sort while partition
- Move number on far position (ex. `top_a` to `bottom_b`) very expensive try to avoid.
  - while partition chunk select smarter position and better pivot.

- Sort on base case not effiency.
  - If there are base case size 3 on any position I can configure instruction by [this picture](https://github.com/pvudthic/Push_swap42/blob/main/assets/optimize_base.png) show you how I reduce instruction by analysis case by case
    - **notes** I use 
    - position_1 for `top_a`
    - position_2 for `top_b`
    - position_3 for `bottom_a`
    - position_4 for `bottom_b`
