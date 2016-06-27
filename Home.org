#+TITLE: Introduction to Algorithms
#+AUTHOR: 陈一鸣 12307130174
#+FILETAGS: @SCHOOL
#+OPTIONS: toc:nil

* Course Info
** Teacher
   - 沙朝锋
   - [[mailto:cfsha@fudan.edu.cn][cfsha]]
** TA
   - 刘嵩
   - 15121117579
   - [[mailto:14210240013@fudan.edu.cn][14210240013]]
** Textbook
   - [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf][Introduction to Algorithms]]
   - [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Probability%20and%20Computing.pdf::3][Probability and Computing]]
** 评分
   - 作业
   - 期中
   - 期末 6.23
** [[http://clrs.skanev.com/index.html][Introduction to Algorithms study group]]
   [2016-03-10 Thu 16:58]
** DONE Midterm Exam
   CLOSED: [2016-04-28 Thu 15:40] SCHEDULED: <2016-04-28 Thu>
   :LOGBOOK:
   - State "DONE"       from "TODO"       [2016-04-28 Thu 15:40]
   :END:
*** DONE Review Algorithm midterm exam
    CLOSED: [2016-04-28 Thu 20:06] SCHEDULED: <2016-04-26 Tue>
    :PROPERTIES:
    :LAST_REPEAT: [2016-04-25 Mon 22:44]
    :END:
    :LOGBOOK:
    - State "DONE"       from "NEXT"       [2016-04-28 Thu 20:06]
    CLOCK: [2016-04-28 Thu 09:10]--[2016-04-28 Thu 09:35] =>  0:25
    CLOCK: [2016-04-27 Wed 20:28]--[2016-04-27 Wed 20:50] =>  0:22
    - State "DONE"       from "NEXT"       [2016-04-25 Mon 22:44]
    CLOCK: [2016-04-25 Mon 22:08]--[2016-04-25 Mon 22:30] =>  0:22
    CLOCK: [2016-04-25 Mon 13:36]--[2016-04-25 Mon 14:02] =>  0:26
    CLOCK: [2016-04-25 Mon 10:05]--[2016-04-25 Mon 10:30] =>  0:25
    CLOCK: [2016-04-25 Mon 09:03]--[2016-04-25 Mon 09:29] =>  0:26
    CLOCK: [2016-04-23 Sat 16:35]--[2016-04-23 Sat 17:00] =>  0:25
    CLOCK: [2016-04-21 Thu 09:26]--[2016-04-21 Thu 09:51] =>  0:25
    :END:
**** Chapter 1
**** Chapter 2
**** Chapter 3
**** Chapter 4
**** Chapter 7
**** Chapter 9
**** Chapter 11
**** Chapter 15
**** Chapter 16
**** Chapter 17
**** Chapter 30
** TODO Final Exam @Z2307B
   SCHEDULED: <2016-06-23 Thu 13:30-15:30>
*** TODO 期末复习
    SCHEDULED: <2016-06-20 Mon ++1d>
    :PROPERTIES:
    :LAST_REPEAT: [2016-06-19 Sun 20:53]
    :END:
    :LOGBOOK:
    - State "DONE"       from "NEXT"       [2016-06-19 Sun 20:53]
    CLOCK: [2016-06-19 Sun 10:22]--[2016-06-19 Sun 10:49] =>  0:27
    CLOCK: [2016-06-19 Sun 09:44]--[2016-06-19 Sun 10:11] =>  0:27
    CLOCK: [2016-06-18 Sat 13:17]--[2016-06-18 Sat 13:30] =>  0:13
    CLOCK: [2016-06-18 Sat 12:34]--[2016-06-18 Sat 12:59] =>  0:25
    CLOCK: [2016-06-18 Sat 10:42]--[2016-06-18 Sat 11:07] =>  0:25
    CLOCK: [2016-06-18 Sat 09:35]--[2016-06-18 Sat 10:00] =>  0:25
    :END:
*** 贪心
*** 最大流
*** NPC
*** 渐近算法
*** 线性规划
**** 建模
**** 对偶问题
* Algorithms
* Divide and Conquer
** Subtitution Method
** Recursion-tree Method
** Master Method
*** Intuition
    - Three common cases:
      - Running time dominated by cost at leaves
      - Running time evenly distributed throughout tree
      - Running time dominated by cost at root
    - Thus, to solve recurrence we need only characterize the dominant term in each
      case.
*** Case 1
*** Case 2
    - If $f(n) = \Theta(n^{\log_b a} lg^k n)$,
    - then $T(n) = \Theta(n^{\log_b a} lg^{k+1} n)$
*** Case 3
    - If $f(n) = \Omega(n^{\log_b a + \epsilon})$ for some constant $\epsilon > 0$
    - Also, need "regularity condition":

      $\exists c < 1$ and $n_0 > 0$ such that

      $af(n/b) \leq cf(n) \forall n > n_0$
** [[skim:/home/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture2.pdf::13][MT Strategy]]
   - $T(n) = T(\sqrt{n}) + 1$

     令 n = 2^m
** [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::96][Matrix Multiplication]]
*** [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::97][Divide and Conquer]]
*** [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::100][Strassen's method]]
** [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::919][Polynomials and the FFT]]
*** [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::919][Polynomial multiplication]]
    - $P(x)S(x) + R(x)Q(x) = (P(x)+Q(x))(R(x)+S(x)) - P(x)R(x) - Q(x)S(x)$
*** [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::927][The DFT and FFT]]
    - [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::929][Halving lemma]]
    - [[skim:/home/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::930][The FFT]]
    - [[skim:/home/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture13.pdf::30][Inverse DFT]]
    - [[skim:/home/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture13.pdf::32][FFT-based algorithm for polynomial multiplication]]
** 随机算法确定矩阵 AB=C
   随机取若干个 x 测试 A(Bx) = Cx
* DONE Homework #1
  CLOSED: [2016-03-14 Mon 14:04] SCHEDULED: <2016-03-14 Mon 12:10> DEADLINE: <2016-03-14 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-03-14 Mon 14:04]
  CLOCK: [2016-03-10 Thu 16:54]--[2016-03-10 Thu 17:06] =>  0:12
  CLOCK: [2016-03-10 Thu 16:42]--[2016-03-10 Thu 16:44] =>  0:02
  CLOCK: [2016-03-08 Tue 16:10]--[2016-03-08 Tue 16:13] =>  0:03
  CLOCK: [2016-03-08 Tue 15:45]--[2016-03-08 Tue 15:46] =>  0:01
  :END:
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::60][2.3-7]]
   CLOSED: [2016-03-08 Tue 15:51]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-08 Tue 15:51]
   CLOCK: [2016-03-08 Tue 15:46]--[2016-03-08 Tue 15:51] =>  0:05
   :END:
   1. Sort set S
   2. Check for all num in S if x - num is in set S using binary search.
      If there is one, return True

      #+BEGIN_SRC python
        S.sort()
        for num in S:
            if bisect(S, x - num):
                return True
        return False
      #+END_SRC
      1. Two pointers

         ~i = 0, j = len(S), i+=1 or j-=1~

      2. Hash Table
   3. If there is none, return False
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::60][2-1]]
   CLOSED: [2016-03-08 Tue 16:10]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-08 Tue 16:10]
   CLOCK: [2016-03-08 Tue 15:51]--[2016-03-08 Tue 16:10] =>  0:19
   :END:
   1. The total worst-case time is the products of each sorts' worst-case time.
      1. Insertion sort runs in $\Theta(n^2)$ worst-case time. There are n/k
         sublists, each of length k.
      2. So each sort runs in $\Theta(k^2)$ worst-case time.
      3. So All n/k sorts runs in $n/k * \Theta(k^2) = \Theta(k^2 * n/k)$
         worst-case time.
   2. Use a heap
      #+BEGIN_SRC python :results output
        import heapq

        def merge(*lists):
            heap = heapq.merge(*lists)
            return list(heap)

        print(merge([1], [2], [3]))
        assert(merge([1], [2], [3]) == [1, 2, 3])

        print(merge([1, 3, 5, 7], [2, 4, 6, 8]))
        assert(merge([1, 3, 5, 7], [2, 4, 6, 8]) == [1, 2, 3, 4, 5, 6, 7, 8])

        print("tests passed")
      #+END_SRC

      #+RESULTS:
      : [1, 2, 3]
      : [1, 2, 3, 4, 5, 6, 7, 8]
      : tests passed

      1. Build a heap using all the first elements of the n/k sublists. $\Theta(n/k
         \lg(n/k))$
      2. Pop the smallest element from this heap, and add it to the result. $\Theta(1)$
      3. Add the next element from the same sublist of the last popped element to
         the heap. $\Theta(\lg(n/k))$
      4. Repeat 2 and 3 until all sublists are empty.
      5. Repeat 2 until the heap is empty.
   3. 1

      $\Theta(n1 + n\lg(n/1)) = \Theta(n + n\lg{n}) = \Theta(n\lg{n})$
   4. We need to choose a k which is not too big and not too small. Between 1 and
      $\lg{n}$
      - 满足插入排序比归并排序快的最大值
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::117][4.5-1]]
   CLOSED: [2016-03-10 Thu 16:42]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-10 Thu 16:42]
   CLOCK: [2016-03-10 Thu 16:41]--[2016-03-10 Thu 16:42] =>  0:01
   CLOCK: [2016-03-08 Tue 16:13]--[2016-03-08 Tue 16:25] =>  0:12
   :END:
   $n^{\log_b a} = n^{\log_4 2} = n^0.5$

   1. $T(n) = 2T(n/4) + 1$
      1. $f(n) = 1 = O(n^{0.5-\epsilon})$
      2. So, we can apply case 1 of the master theorem
      3. $T(n) = \Theta(n^0.5)$
   2. $T(n) = 2T(n/4) + \sqrt{n}$
      1. $f(n) = \sqrt{n} = \Theta(n^{0.5-\epsilon})$
      2. So, we can apply case 2 of the master theorem
      3. $T(n) = \Theta(n^0.5 \lg{n})$
   3. $T(n) = 2T(n/4) + n$
      1. $f(n) = n = \Omega(n^{0.5+\epsilon})$
      2. And $af(n/b) = 2 * n / 4 = n * 0.5 \leq 0.5 *n = 0.5 f(n)$
      3. So, we can apply case 3 of the master theorem
      4. $T(n) = \Theta(n)$
   4. $T(n) = 2T(n/4) + n^2$
      1. $f(n) = n^2 = O(n^{0.5+\epsilon})$
      2. But $af(n/b) = 2 * (n / 4)^2 = n^2 / 8$, there exists no c < 1 that
         $af(n/b) \leq c f(n)$
      2. So, we can't use the master theorem to get its time complexity bounds.
***
** DONE 3-3
   CLOSED: [2016-03-10 Thu 16:54]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-10 Thu 16:54]
   CLOCK: [2016-03-10 Thu 16:44]--[2016-03-10 Thu 16:54] =>  0:10
   :END:
   $(\sqrt{2})^{\lg{n}} = \sqrt{n} \sqrt{2}^{\lg{n}} = 2^{1/2\lg{n}} = 2^{\lg{\sqrt{n}}} = \sqrt{n} n! \lt n^n = 2^{\lg{n^n}} = 2^{n\lg{n}} n^{1/\lg{n}} = n^{\log_n{2}} = 2 n^{\lg{\lg{n}}} = (2^{\lg{n}})^{\lg\lg{n}} = (2^{\lg\lg{n}})^{\lg{n}} = (\lg{n})^{\lg{n}} \lg^2{n} = 2^{\lg{\lg^2{n}}} = o(2^{\sqrt{2\lg{n}}})$

   The order is thus:

   1. $1 = n^{1/\lg{n}}$
   2. $\lg(\lg^*n)$
   3. $\lg^*n \simeq \lg^*{(\lg{n})}$
   4. $2^{\lg^*n}$
   5. $\ln{\ln{n}}$
   6. $\sqrt{\lg{n}}$
   7. $\ln{n}$
   8. $\lg^2{n}$
   9. $2^{\sqrt{2\lg{n}}}$
   10. $(\sqrt{2})^{\lg{n}}$
   11. $n = 2^{\lg{n}}$
   12. $n\lg{n} \simeq \lg(n!)$
   13. $n^2 = 4^{\lg{n}}$
   14. $n^3$
   15. $(\lg{n})!$
   16. $n^{\lg\lg{n}} = (\lg{n})^{\lg{n}}$
   17. $(\frac{3}{2})^n$
   18. $2^n$
   19. $n \cdot 2^n$
   20. $e^n$
   21. $n!$
   22. $(n + 1)!$
   23. $2^{2^n}$
   24. $2^{2^{n + 1}}$
** NEXT 4-3
   :LOGBOOK:
   CLOCK: [2016-03-10 Thu 19:05]--[2016-03-10 Thu 19:09] =>  0:04
   CLOCK: [2016-03-10 Thu 17:06]--[2016-03-10 Thu 17:08] =>  0:02
   :END:
   1. $T(n) = 4T(n/3) + n\lg{n}$

      $\Theta(n^{\log_3{4}})$ by the master method.

   2. $T(n) = 3T(n/3) + n/\lg{n}$

      It's $\Theta(n\lg\lg{n})$.

      + Same as 5.

   3. $T(n) = 4T(n/2) + n^2\sqrt{n}$

      $\Theta(n^2\sqrt{n}) = \Theta(n^{2.5})$ by the master method ($\log_2{4} = 2 <2.5$).

   4. $T(n) = 3T(n/3 - 2) + n/2$

      We can ignore the $-2$ and using the master method, we arrive at $\Theta(n\lg{n})$.

   5. $T(n) = 2T(n/2) + n/\lg{n}$

      $$ \begin{align} T(n) & = 2T(n/2) + \frac{n}{\lg{n}} = 4(n/4) + 2\frac{n/2}{\lg(n/2)} + \frac{n}{\lg{n}} = 4T(n/4) + \frac{n}{\lg{n} - 1} + \frac{n}{\lg{n}} \\ & = nT(1) + \sum_{i=0}^{\lg{n} - 1}\frac{n}{\lg{n}-i} = nT(1) + n\sum_{i=1}^{\lg{n}}\frac{1}{\lg{n}} \\ & = \Theta(n\lg\lg{n}) \end{align} $$

   6. $T(n) = T(n/2) + T(n/4) + T(n/8) + n$

      We guess $\Theta(n)$:

      $$ \begin{align} T(n) & = cn/2 + cn/4 + cn/8 + n \le (7/8)cn + n \le cn = O(n) \quad (c \ge 8) \\ T(n) & = cn/2 + cn/4 + cn/8 + n \ge (7/8)cn + n \ge cn = \Omega(n) \quad (c \le 8) \end{align} $$

   7. $T(n) = T(n - 1) + 1/n$

      $$ \begin{align} T(n) &= T(n-1) + 1/n = \frac{1}{n} + \frac{1}{n-1} + T(n-2) \\ &= \frac{1}{n} + \frac{1}{n-1} + \frac{1}{n-2} + T(n-3) \\ &= \sum_{i=0}^{n-1}\frac{1}{n-i} = \sum_{i=1}^n\frac{1}{i} = \\ &= \Theta(\lg{n}) \end{align} $$

   8. $T(n) = T(n - 1) + \lg{n}$

      $$ \begin{align} T(n) &= \lg{n} + T(n-1) = \lg{n} + \lg{n-1} + T(n-2) = \\ &= \sum_{i=0}^{n-1}\lg(n - i) = \sum_{i=1}^{n}\lg{i} = \lg(n!) \le \lg{n^n} = n\lg{n} \\ &= \Theta(n\lg{n}) \end{align} $$

   9. $T(n) = T(n - 2) + 1/\lg{n}$

      $$ \begin{align} T(n) &= \frac{1}{\lg{n}} + \frac{1}{\lg{n-2}} + \ldots \\ &= \sum_{i=1}^{n/2}\frac{1}{\lg(2i)} \\ &= \sum_{i=1}^{\infty}\frac{1}{\lg{i}} \\ &= \Theta(\lg\lg{n}) \end{align} $$

      #+BEGIN_QUOTE
      + *Correct Answer* $n/\lg{n}$

        换底公式

        - $$ \begin{align} T(n) &= T(n - 2) + 1/\lg{n} \\ &= 1/\lg{n} + 1/\lg{n -
          2} + 1/\lg{n - 4} + \cdots \\ &= \frac{1}{\lg{2}} + \frac{1}{\lg{4}} +
          \cdots + \frac{1}{\lg{n}} \\ &\leq \log_2{2} + \log_2{4} + \cdots +
          \log_2{n} \end{align} $$

        - $\frac{1}{2}n \log_n{2} \leq \log_2{2} + \log_2{4} + \cdots + \log_2{n}
          \leq cn$

        - 估计为 $n/\lg{n}$ ，代入验证 $T(n) \leq c(n-2)/\lg(n-2) + 1/\lg{n} \leq
          c(n-2)/\frac{1}{2}\lg{n} + \frac{1}{2}/\frac{1}{2}\lg{n} \in
          \frac{n}{\lg{n}}$
      #+END_QUOTE

   10. $T(n) = \sqrt{n}T(\sqrt{n}) + n$

       We guess $T(n) \le cn\lg\lg{n}$:

       $$ \begin{align} T(n) &\le \sqrt{n}c\sqrt{n}\lg\lg\sqrt{n} + n \\ & = cn\lg\lg\sqrt{n} + n \\ & = cn\lg\frac{\lg{n}}{2} + n \\ & = cn\lg\lg{n} - cn\lg{2} + n \\ & = cn\lg\lg{n} + (1 - c)n & (c> 1) \\ &\le cn\lg\lg{n} & = \Theta(n\lg\lg{n}) \end{align} $$
*** COMMENT Answer
    1. $T(n) = 4T(n/3) + n\lg{n}$

       $\Theta(n^{\log_3{4}})$ by the master method.

    2. $T(n) = 3T(n/3) + n/\lg{n}$

       It's $\Theta(n\lg\lg{n})$. Check subtask 5 for the reasoning.

    3. $T(n) = 4T(n/2) + n^2\sqrt{n}$

       $\Theta(n^2\sqrt{n}) = \Theta(n^{2.5})$ by the master method ($\log_2{4} = 2 <2.5$).

    4. $T(n) = 3T(n/3 - 2) + n/2$

       We can ignore the $-2$ and using the master method, we arrive at $\Theta(n\lg{n})$.

    5. $T(n) = 2T(n/2) + n/\lg{n}$

       $$ \begin{align} T(n) & = 2T(n/2) + \frac{n}{\lg{n}} = 4(n/4) + 2\frac{n/2}{\lg(n/2)} + \frac{n}{\lg{n}} = 4T(n/4) + \frac{n}{\lg{n} - 1} + \frac{n}{\lg{n}} \\ & = nT(1) + \sum_{i=0}^{\lg{n} - 1}\frac{n}{\lg{n}-i} = nT(1) + n\sum_{i=1}^{\lg{n}}\frac{1}{\lg{n}} \\ & = \Theta(n\lg\lg{n}) \end{align} $$

    6. $T(n) = T(n/2) + T(n/4) + T(n/8) + n$

       We guess $\Theta(n)$:

       $$ \begin{align} T(n) & = cn/2 + cn/4 + cn/8 + n \le (7/8)cn + n \le cn = O(n) \quad (c \ge 8) \\ T(n) & = cn/2 + cn/4 + cn/8 + n \ge (7/8)cn + n \ge cn = \Omega(n) \quad (c \le 8) \end{align} $$

    7. $T(n) = T(n - 1) + 1/n$

       $$ \begin{align} T(n) &= T(n-1) + 1/n = \frac{1}{n} + \frac{1}{n-1} + T(n-2) \\ &= \frac{1}{n} + \frac{1}{n-1} + \frac{1}{n-2} + T(n-3) \\ &= \sum_{i=0}^{n-1}\frac{1}{n-i} = \sum_{i=1}^n\frac{1}{i} = \\ &= \Theta(\lg{n}) \end{align} $$

    8. $T(n) = T(n - 1) + \lg{n}$

       $$ \begin{align} T(n) &= \lg{n} + T(n-1) = \lg{n} + \lg{n-1} + T(n-2) = \\ &= \sum_{i=0}^{n-1}\lg(n - i) = \sum_{i=1}^{n}\lg{i} = \lg(n!) \le \lg{n^n} = n\lg{n} \\ &= \Theta(n\lg{n}) \end{align} $$

    9. $T(n) = T(n - 2) + 1/\lg{n}$

       $$ \begin{align} T(n) &= \frac{1}{\lg{n}} + \frac{1}{\lg{n-2}} + \ldots \\ &= \sum_{i=1}^{n/2}\frac{1}{\lg(2i)} \\ &= \sum_{i=1}^{\infty}\frac{1}{\lg{i}} \\ &= \Theta(\lg\lg{n}) \end{align} $$

    10. $T(n) = \sqrt{n}T(\sqrt{n}) + n$

        We guess $T(n) \le cn\lg\lg{n}$:

        $$ \begin{align} T(n) &\le \sqrt{n}c\sqrt{n}\lg\lg\sqrt{n} + n \\ & = cn\lg\lg\sqrt{n} + n \\ & = cn\lg\frac{\lg{n}}{2} + n \\ & = cn\lg\lg{n} - cn\lg{2} + n \\ & = cn\lg\lg{n} + (1 - c)n & (c> 1) \\ &\le cn\lg\lg{n} & = \Theta(n\lg\lg{n}) \end{align} $$
** DONE 4-6
   CLOSED: [2016-03-10 Thu 20:03]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-10 Thu 20:03]
   CLOCK: [2016-03-10 Thu 19:44]--[2016-03-10 Thu 20:03] =>  0:19
   CLOCK: [2016-03-10 Thu 19:09]--[2016-03-10 Thu 19:25] =>  0:16
   :END:
   1.
      1. 充分性显然
      2. 必要性
         - $A[i][j] + A[i + 1][j + 1] \leq A[i][j + 1] + A[i + 1][j]$
         - $A[i][j] + A[i][j + 1] \leq A[i][j + 1] + A[i][j]$
         - $A[i][j] + A[i + 1][j] \leq A[i + 1][j] + A[i][j]$
         - $A[i][j] + A[i][j] \leq A[i][j] + A[i][j]$
         - 假设在 $0 \leq d_1 \lt D_1, 0 \leq d_2 \lt D_2$ 时，
           $A[i][j] + A[i + d_1][j + d_2] \leq A[i][j + d_2] + A[i + d_1][j]$ 成立 则
         - $A[i][j] + A[i + D_1 - 1][j + D_2 - 1] \leq A[i][j + D_2 - 1] + A[i + D_1 - 1][j]$
         - $A[i][j + D_2 - 1] + A[i + D_1 - 1][j + D_2] \leq A[i][j + D_2] + A[i + D_1 - 1][j + D_2 - 1]$
         - $A[i + D_1 - 1][j] + A[i + D_1][j + D_2 - 1] \leq A[i + D_1 - 1][j + D_2 - 1] + A[i + D_1][j]$
         - $A[i + D_1 - 1][j + D_2 - 1] + A[i + D_1][j + D_2] \leq A[i + D_1 - 1][j + D_2] + A[i + D_1][j + D_2 - 1]$
         - 上四式相加并左右消去同项，得
           $A[i][j] + A[i + D_1][j + D_2] \leq A[i][j + D_2] + A[i + D_1][j]$
         - 由第二数学归纳法，得证
   2. 由 1 得只需满足 1 中条件即为 Monge array

      改 6 为 8 即可 （会使左上的方格不成立）
      #+BEGIN_QUOTE
      - *Correct Answer*

        改 22 为 24
      #+END_QUOTE
   3. 用反证法证明
      1. 假设存在 $i \lt j, f(i) \gt f(j) \gt 0$
      2. 由 f(i) 的定义， $A[i][f(i) - 1] \gt A[i][f(i)], A[j][f(j) + 1] \gt A[i][f(j)]$
      3. $A[i][f(i) - 1] + A[j][f(j) + 1] \gt A[i][f(i)] + A[j][f(j)]$
      4. 这与 Monge array 的定义矛盾
   4. 由 3 中的结论，奇数行的最小元素在相邻偶数行的最小元素之间，故利用相邻偶数行的结果即能线性时间找到最小值

      总时间复杂度为 O(m + n)
   5. $T(n, m) = \begin{cases}{2T(n/2, m) + O(m + n)} & {n > 1}\\{O(m)} & {n = 1}\end{cases}$

      由主定理，总时间复杂度为 $O(m + n \log{m})$
** NEXT 30-2
   :LOGBOOK:
   CLOCK: [2016-03-10 Thu 20:12]--[2016-03-10 Thu 20:28] =>  0:16
   CLOCK: [2016-03-10 Thu 20:03]--[2016-03-10 Thu 20:05] =>  0:02
   :END:
   1.
      1. 两个 Toeplitz 矩阵的和也是 Toeplitz 矩阵
      2. 两个 Toeplitz 矩阵的积不一定是 Toeplitz 矩阵
   2. 只存第一行和第一列的值，相加时将第一行和第一列分别相加即为 O(n) 的加法
   3. 将行和列二分相乘，再将结果合并
      #+BEGIN_QUOTE
      - *Correct Answer*
        - $A(x) = a_{1}x + \cdots a_{2n-1}x$
        - $B(x) = b_{1}x + \cdots b_{n}x$
        - $C(x) = A(x)B(x)$
        - 利用快速傅利叶变换求
      #+END_QUOTE
   4. 左上和右下的矩阵相同，利用这个特点可以优化
      #+BEGIN_QUOTE
      - *Correct Answer*
        - $C_{ij} &= \sum_{k=1}^n A_{ik} B_{kj} \\
          &= A_{i1} B_{1j} + \sum_{k=2}^n A_{ik} B_{kj} \\
          &= A_{i1} B_{1j} + \sum_{k=1}^n A_{(i-1)k} B_{k(j-1)} - A{(i-1)n}B_{n(j-1)} \\
          &= A_{i1} B_{1j} + C_{(i-1)(j-1)} - A{(i-1)n}B_{n(j-1)}$
        - $O(n^2+n\lg{n})$
      #+END_QUOTE
** CANCELLED COMMENT 可否交电子版作业
   CLOSED: [2016-03-10 Thu 21:25] SCHEDULED: <2016-03-10 Thu 13:30>
   :LOGBOOK:
   - State "CANCELLED"  from "TODO"       [2016-03-10 Thu 21:25]
   :END:
   [2016-03-09 Wed 20:12]
** DONE Preview chapter 5, 7, 8, 9
   CLOSED: [2016-03-17 Thu 21:12] SCHEDULED: <2016-03-16 Wed> DEADLINE: <2016-03-17 Thu>
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-17 Thu 21:12]
   CLOCK: [2016-03-17 Thu 12:26]--[2016-03-17 Thu 12:37] =>  0:11
   CLOCK: [2016-03-17 Thu 10:22]--[2016-03-17 Thu 10:47] =>  0:25
   :END:
* Sorting and Order Statistics
** Quicksort
** Probability
*** [[skim:/home/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture3.pdf::51][Union bound]]
** [[skim:/home/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture4.pdf::4][Comparison sort]]
** Bonus
*** Frequent item
    - Frequent item: $count_i \geq \epsilon n (0 \lt \epsilon \lt 1)$
      - Solution 1 :: Hash Table
      - Solution 2 ::
           Misra Gries alg(1983)

           Extension of [[https://leetcode.com/problems/majority-element-ii/][Majority Element II | LeetCode OJ]]
*** Distinct item
    - Distinct item: $count_i \geq 1$
      #+BEGIN_EXAMPLE
        z <- 1

        process a_j
            if hash(a_j) < z
                z <- hash(a_j)

        return (1 / z) - 1
      #+END_EXAMPLE
      - Lemma

        $E[z] = \frac{1}{d + 1}$

        - Proof

          $E[z] = \int_0^1 P_r[z \geq x] dx = \int_0^1 (1 - x)^d dx = \frac{1}{d + 1}$

* DONE Homework #2
  CLOSED: [2016-03-30 Wed 15:19] DEADLINE: <2016-03-28 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-03-30 Wed 15:19]
  :END:
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::206][7.4-5]]
   CLOSED: [2016-03-23 Wed 09:55]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-23 Wed 09:55]
   CLOCK: [2016-03-23 Wed 09:36]--[2016-03-23 Wed 09:55] =>  0:19
   :END:
   1. Time complexity
      - Quicksort part
        - $T(n) = \begin{cases} O(1) & n \leq k \\ 2T(n / 2) + \Theta(n) & n \gt k \end{cases}$
        - $T(n) = O(n \lg(n / k))$
      - Insertion sort part
        - We only need to do insertion sort for every subarray each with fewer than k elements.
        - Each time complexity is $O(k_i * k_i) = O(k_i * k)$
        - $\sum_i{k_i} = n$
        - $\sum_i{k_i * k} = k * \sum_i{k_i} = k * n$
        - $T'(n) = O(nk)$
      - So the total time complexity is $O(nk + n \lg(n / k))$
   2. How to pick k?
      - In theory
        - $nk + n \lg(n / k) \leq n \lg(n)$
        - $n \lg(1 / k) \leq -nk$
        - $\lg(k) \geq k$
        - Which is impossible
      - In practice
        - Insertion sort has better constant term (say $c_i$) than quick sort (say $c_q$)
        - $c_i nk + c_q n \lg(n / k) \leq c_q n \lg(n)$
        - $c_q n \lg(1 / k) \leq -c_i nk$
        - $\lg(k) \geq \frac{c_i}{c_q}k$
        - Which is doable
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::209][7-5]]
   CLOSED: [2016-03-23 Wed 10:41]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-23 Wed 10:41]
   CLOCK: [2016-03-23 Wed 10:38]--[2016-03-23 Wed 10:41] =>  0:03
   CLOCK: [2016-03-23 Wed 10:08]--[2016-03-23 Wed 10:33] =>  0:25
   CLOCK: [2016-03-23 Wed 09:55]--[2016-03-23 Wed 10:01] =>  0:06
   :END:
   1. $p_i = \frac{6(i-1)(n-i)}{n(n-1)(n-2)}$
   2. $3/2$
      - $p_{\frac{n+1}{2}} = \frac{6(\frac{n+1}{2}-1)(n-\frac{n+1}{2})}{n(n-1)(n-2)}$
      - $p_{\frac{n+1}{2}} = \frac{3(n-1)}{2n(n-2)} \geq \frac{3}{2(n-1)} \geq \frac{3}{2} \frac{1}{n}$
   3. $39/27$
      - Original probability
        - $p = \frac{1}{3}$
      - Improved probability
        - $p' = \int_{n/3}^{2n/3}{\frac{6(i-1)(n-i)}{n(n-1)(n-2)}}$
        - $p' = \frac{6}{n(n-1)(n-2)}\int_{n/3}^{2n/3}{(i-1)(n-i)}$
        - $p' = \frac{6}{n(n-1)(n-2)}(\frac{13}{162}n^3 - \frac{1}{6}n^2)$
        - $p' = 6(\frac{\frac{13}{162}n^3 - \frac{1}{6}n^2}{n(n-1)(n-2)})$
        - $p' = \frac{13}{27}$
      - Improved ratio
        - $r = \frac{13}{27} \div \frac{1}{3} = \frac{39}{27}$
   4. If this algorithm can always pick the medium, it can reduce the time
      complexity to $O(n\lg{n})$. But it can't guarantee that. So, this algorithm
      is still a $\Omega(n\lg{n})$ algorithm.
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::236][9.1-2]]
   CLOSED: [2016-03-23 Wed 10:47]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-23 Wed 10:47]
   CLOCK: [2016-03-23 Wed 10:41]--[2016-03-23 Wed 10:47] =>  0:06
   :END:
   - Split the input in pairs and compare each pair.
     - Use the larger one to compare with the maximum value
     - Use the smaller one to compare with the minimum value
   - This algorithm needs to perform $3n/2 - 2$ comparisons if n is even, $3n/2 -
     2 + 1$ comparisons if n is odd.
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::246][9-3]]
   CLOSED: [2016-03-23 Wed 18:50]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-03-23 Wed 18:50]
   CLOCK: [2016-03-23 Wed 18:15]--[2016-03-23 Wed 18:50] =>  0:35
   CLOCK: [2016-03-23 Wed 10:47]--[2016-03-23 Wed 10:57] =>  0:10
   :END:
   - $U_i(n)$ Algorithm
     + If $i \geq n/2$, we just use ~SELECT~ directly.
     + Otherwise
       1. Split the input into pairs and get the smaller ones of each of them, but
          still keep the larger ones
       2. Call this algorithm recursively to find the ith smallest element of the
          smaller ones
       3. Get the first ith pairs by their smaller element
       4. Use ~SELECT~ to find the ith smallest element of them, and this is the
          answer
   - $U_i(n) = \lfloor n/2 \rfloor + U_i(\lceil n/2 \rceil) + T(2i)$
     - $U_i(n) = \lfloor n/2 \rfloor + \lfloor n/4 \rfloor + U_i(\lceil n/4 \rceil) + T(2i) + T(2i)$
     - $U_i(n) = \sum_{j=2}^{i}{\lfloor n/j \rfloor} + T(n/i) + T(2i) \lg{(n/i)}$
     - $U_i(n) = \sum_{j=2}^{i}{\lfloor n/j \rfloor} + n/i + T(2i) \lg{(n/i)}$
     - $U_i(n) = n + O(T(2i) \lg{(n/i)})$
   - $U_i(n) = n + O(T(2i)\lg(n/i))$
     - $U_i(n)= n + O(O(1)\lg(n/i))$
     - $U_i(n)= n + O(\lg{n} - \lg{i})$
     - $U_i(n)= n + O(\lg{n} - O(1))$
     - $U_i(n)= n + O(\lg{n})$
   - $U_i(n) = n + O(T(2i)\lg(n/i))$
     - $U_i(n) = n + O(T(2n/k)\lg(n/(n/k)))$
     - $U_i(n) = n + O(T(2n/k)\lg{k})$
** CANCELLED Preview Hash table
   CLOSED: [2016-03-24 Thu 13:32] DEADLINE: <2016-03-24 Thu>
   :LOGBOOK:
   - State "CANCELLED"  from "TODO"       [2016-03-24 Thu 13:32]
   :END:
** NEXT [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::290][11.3-5]]
   :LOGBOOK:
   CLOCK: [2016-03-27 Sun 19:54]--[2016-03-27 Sun 20:19] =>  0:25
   :END:
   - Let $n = |U|, m = |B|$
   - For each slot i in B with x_i elements, there are $C_{x_i}^2 =
     \frac{x_i(x_i-1)}{2}$ collisions
   - A function from $\mathcal{H}$ makes a $(d_1, d_2, \dots, d_m)$ distribution of
     n elements into B.
   - The total number of collisions for each hash function is
     $\sum_{i=1}^m{\frac{d_i(d_i-1)}{2}} = \frac{\sum_{i=1}^m{d_i^2}}{2} -
     \frac{\sum_{i=1}^m{d_i}}{2} \geq \frac{n^2/m}{2} - \frac{n}{2}$
   - Then total collisions is more than or equal to
     $|\mathcal{H}|*(\frac{n^2/m}{2} - \frac{n}{2})$
   - Thus $|\mathcal{H}|max(Pr\{h(k)=h(l)\}) \geq |\mathcal{H}| * \frac{n(n-m)}{2m}$
   - $max(Pr\{h(k)=h(l)\}) \geq \frac{n-m}{(n-1)m} \geq \frac{n-m}{nm} =
     \frac{1}{m} - \frac{1}{n} = \frac{1}{|B|} - \frac{1}{|U|}$
   - So $\epsilon \geq \frac{1}{|B|} - \frac{1}{|U|}$
** TODO [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::290][11.3-6]]
   - Let $k=\{k_0, k_1, \dots, k_{n-1}\} \in U, l=\{l_0, l_1, \dots, l_{n-1}\} \in
     U, k_i \neq l_i, b \in \mathbb{Z}_p$.
   - We have $\begin{align} Pr\{h_b(k) = h_b(l)\} &= Pr\{h_b(k) – h_b(l) = 0\}\\ &=
     Pr\{\sum_{j=0}^{n-1}(k_j-l_j)*b^j) = 0\}. \end{align}$
   - Here $\sum_{j=0}^{n-1}(k_j-l_j)*b^j) = 0$ is a $(n-1)$-degree polynomial,
     which should have at most $n-1$ roots in $\mathbb{Z}_p$.
   - $Pr\{\sum_{j=0}^{n-1}(k_j-l_j)*b^j) = 0\} \leq (n-1)/p, b \in Zp$
   - $Pr\{h_b(k) = h_b(l)\} \leq (n-1)/p, b \in \mathbb{Z}_p$
   - $\mathcal{H}$ is $((n – 1)/p)-universal$.
** TODO [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::303][11-1]]
   - The table is at most half full. Hence under the uniform hashing assumption,
     the probability of the first probe failing is at most $1/2$. The ratio of
     empty to filled slots increases with each failed probe, hence the conditional
     probability of failing at the jth probe given that all probes up to $j−1$ has
     failed is less than $1/2$. Hence, the probability of a sequence of k failures
     is at most $(1/2)^k$.
   - Substituting $k = 2 \lg n = \lg{n^2}$ into part $1$ gives a probability of
     failure of no more than $2^{− \lg n^2} = 1/n^2$.
   - We have $$ P\{X > 2 \lg{n}\} \leq \sum_{i=1}^nP\{X_i > 2\lg{n}\} \leq n/n^2 =
     1/n$$.
   - The expected length of the longest probe:
     $$ \begin{align}
     E[X] &= \sum_{i=1}^niP\{X=i\}\\
     & \leq 2 \lg n P\{X \leq 2 \lg n\} + n P \{X > 2 \lg n\}\\
     & \leq 2 \lg n + 1\\
     & = O(\lg n)
     \end{align} $$
** NEXT [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::304][11-2]]
   :LOGBOOK:
   CLOCK: [2016-03-27 Sun 20:23]--[2016-03-27 Sun 20:38] =>  0:15
   :END:
   - $Q_k$
     - Pick k keys from n keys $C_n^k$
     - Put these k keys into one particular slot $(\frac{1}{n})^k$
     - Put other n-k keys into other slots $(1 - \frac{1}{n})^{n-k}$
     - Hense $Q_k = (\frac{1}{n})^k (1 - \frac{1}{n})^{n-k} C_n^k$
   - The probability of the event $M = k$ is equal to $Pr\{\cup_{i=1}^nE_i\}$, where $E_i$ is the event that slot $i$ has the maximum number of elements and that slot $i$ has exactly $k$ elements.
     The probability of a union of a set of events is bounded by the sum of the probabilities of those events (with equality if and only if those events are mutually exclusive), so $Pr\{M = k\} \leq \sum_{i=1}^n Pr\{E_i\} = nPr\{E_1\}$ due to symmetry. Finally, observe that the event $E_i$ subsumes the event that exactly $k$ keys hash to slot $i$, because $E_i$ represents the event {$k$ keys hash to $i$ and $i$ has the maximum number of elements}. Thus, $P r\{E_i\} \leq Q_k$. Combining this with the previous equation yields
     $$P_k=Pr\{M=k\}\leq nPr\{E_1\}\leq nQ_k$$
   - $$ \begin{align}
     Q_k &= (\frac{1}{n})^k(1-\frac{1}{n})^{n-k}\binom{n}{k}\\
     &\leq (\frac{1}{n})^k\binom{n}{k} & \text{Since }(1-\frac{1}{n})^{n-k}\leq 1\\
     & \leq (\frac{1}{n})^k(\frac{en}{k})^k\\
     &= (\frac{e}{k})^k
     \end{align} $$
   - We will find a $c > 1$ such that $(e/k_0)^{k_0} < 1/n^3$. Since $(e/k)^k$ is a decreasing function for $k > e$ (when $e/k < 1$), this means that $Q_k < 1/n^3$ for $k \geq k0$. Finally, combining this with the result of part (2) will yield the desired bound on $P_k$.
     Thus, we want $(e/k_0)^{k_0} < 1/n^3$. Taking lg of both sides yields
     $$ \begin{align}
     k_0\lg(e/k_0) &< -3\lg n\\
     k_0(\lg e-\lg k_0) &< -3\lg n\\
     \frac{c\lg n}{\lg \lg n}(\lg e-\lg \frac{c \lg n}{\lg \lg n}) &< -3\lg n\\
     \frac{c\lg n}{\lg \lg n}(\lg e-\lg c -\lg \lg n + \lg \lg \lg n) &< -3\\
     \frac{c\lg n}{\lg \lg n}(-\lg e+\lg c +\lg \lg n - \lg \lg \lg n)&> 3\\
     \end{align} $$
     For $c > e$, the $\lg c$ term is larger than the $\lg e$ term, so we need to make sure the rest of the left side is greater than the right side, i.e.
     $$ \begin{align}
     \frac{c\lg n}{\lg \lg n}(\lg \lg n - \lg \lg \lg n)&> 3\\
     c & > \frac{3 \lg \lg n}{\lg \lg n - \lg \lg \lg n}\\
     c & > \frac{3}{1 - \frac{\lg \lg \lg n}{\lg \lg n}}\\
     \end{align} $$
     As n gets large, the second term in the denominator will go to zero; in fact for
     $n \geq 16$ we have $\frac{\lg \lg \lg n}{\lg \lg n} \leq 1/2$ so the right hand side is $\leq 6$.
     Thus, we can choose an appropriate constant $c$ to guarantee that $(e/k_0)^{k_0} < 1/n^3$ and therefore $Q_k < 1/n^3$ for $k \geq k_0$. Thus, $P_k \leq nQ_k < 1/n^2$ for $k \geq k_0$.
   - $$ \begin{align}
     E[M] & = \sum_{i=1}^ni*Pr\{M=i\}\\
     & = \sum_{i=1}^{k_0}i*Pr\{M=i\}+\sum_{i=k_0+1}^{n}i*Pr\{M=i\}\\
     & \leq k_0\sum_{i=1}^{k_0}i*Pr\{M=i\}+n\sum_{i=k_0+1}^{n}i*Pr\{M=i\}\\
     & = k_0Pr\{M\leq k_0\}+nPr\{M>k_0\}\\
     & = n*Pr\{M>\frac{c\lg n}{\lg \lg n}\} +\frac{c \lg n}{\lg \lg n}*Pr\{M \leq \frac{c \lg n}{\lg \lg n}\}
     \end{align} $$
     Then from 4 we have:
     $$ \begin{align}
     E[M] &\leq (n)(n-k_0)(1/n^2)+\frac{c \lg n}{\lg \lg n}*1\\
     &\leq (n)(n)(1/n^2)+\frac{c \lg n}{\lg \lg n}\\
     \end{align} $$
     Thus, $E[M] \leq 1+c\lg n / \lg \lg n = O(\lg n/ \lg \lg n)$.
* Hashtable
  :LOGBOOK:
  CLOCK: [2016-04-05 Tue 21:38]--[2016-04-05 Tue 22:11] =>  0:33
  :END:
** Hash Functions
*** Ball-and-Bin (Ideally)
    - n 个球随机地扔到 n 个桶里
    - $Pr[E] \geq 1 - \frac{1}{n^c}, \text{w.h.p, with high probability}$
    - $\max_i L_i \leq \frac{\log{n}}{\log{\log{n}}}$
*** Division method
*** Multiplication method example
    - A similar hash function
      - $h_{a,b}(x) = ((ax + b) \mod p) \mod m)$
*** Dot-product method
*** 2-universal hashing
    - Definition (2-universal)

      Let $U$ be a universe of keys, and let $H$ be a finite collection of hash
      functions, each mapping $U$ to $\{0, 1, \dots, m-1\}$. We say $H$ is universal
      if for all $x, y \in U$, where $x \neq y$, we have $|\{h \in H: h(x) = h(y)\}|
      \leq 1/m$

      - k-universal
        - $x_1, \dots, x_k \in U$
        - $y_1, \dots, y_k \in \{m\}$
        - $Pr[h(x_i) = y_i, i=1, \dots, k] \leq \frac{1}{m^{k-1}}$
      - Example
        - $\{0, 1\}^d \rightarrow \{0, 1\}^k$
        - Prove $h(\vec{x}) = M\vec{x} \mod 2, M \in \{0, 1\}^{k*d}$ is a
          2-universal hash function
          - Let $M = [\vec{M}_1, \dots, \vec{M}_d]$
          - For any $x_i \neq y_i$
            - $x_1 \vec{M}_1 + \sum_{i=2}^{d}x_i \vec{M}_i = y_1 \vec{M}_1 +
              \sum_{i=2}^{d}y_i \vec{M}_i$
            - $(x_1 - y_1) \vec{M}_1 = -\sum_{i=2}^{d}(x_i - y_i) \vec{M}_i$
        - But it's not a good hash function, since ${0}^d$ will always be hashed
          into ${0}^k$
    - Constructing a set of universal hash functions
      - Dot-product method
*** Collisions at level 2
    - $Pr[x \geq t] \leq \frac{E[x]}{t}$
      - $\int_0^{t}xp(x)dx + \int_t^{+\infty}xp(x)dx \geq tPr[x \geq t]$
*** Consistent Hashing
    - 将 item Hash 到 [0, 1] 区间上
    - 将 machine 也 Hash 到 [0, 1] 区间上
    - 把 item 存到 Hash 值最近的 machine 上（BST 的  ~Successor()~ ）
** Resolving sollisions by open addressing
*** Probing strategies
    - Linear probing
      - $h(k, i) = (h'(k) + i) \mod m$
      - Suffers from *primary clustering*
    - Double hashing
      - $h(k, i) = (h'(k) + i \times h_2(k)) \mod m$
      - $h_2(k)$ must be relatively prime to $m$
        - Make $m$ a power of 2 and design $h_2(k)$ to produce only odd numbers
*** Analysis of open addressing
    - We make the assumptions of *uniform hashing*:
      - Each key is equally likely to have any one of the $m!$ permutations as its
        probe sequence.
    - *Theorem*: Given an open-addressed hash table with load factor $a = n/m < 1$,
      the expected number of probes in an unsuccessful search is at most $1/(1–a)$.
      - Proof.
      - At least one probe is always necessary.
      - With probability n/m, the first probe hits an occupied slot, and a second
        probe is necessary.
      - With probability (n–1)/(m–1), the second probe hits an occupied slot, and a
        third probe is necessary.
      - With probability (n–2)/(m–2), the third probe hits an occupied slot, etc.
      - $Pr[X \geq i] = \frac{n}{m} \frac{n - 1}{m - 1} \cdots \frac{n - (i -
        1)}{m - (i - 1)} \frac{n - i}{m - i} \leq (\frac{n}{m})^i = \alpha^i$
      - $E[X] = \sum_{i=1}^{\infty}{Pr[X \geq i]} \leq \sum_{i=1}^{\infty}{\alpha^i}
        = 1/(1-\alpha)$
** [[https://en.wikipedia.org/wiki/Count%25E2%2580%2593min_sketch][Count–min sketch - Wikipedia, the free encyclopedia]]
*** [[http://dimacs.rutgers.edu/~graham/pubs/papers/cmencyc.pdf][cmencyc.pdf]]
* Amortized Analysis
** Three techniques
   - Aggregate method
   - Accounting method
   - Potential method
** Binary Counter
   - Data Structure ::
        k-bit array, counting numbers from $0$ to $2^k-1$
   - Operation ::
        Increment
   - Cost ::
        Number of bits flipped
        #+BEGIN_EXAMPLE
          00000
          00001 Cost=1
          00010 Cost=2
          00011 Cost=1
          00100 Cost=3
        #+END_EXAMPLE
** Aggregate method
   - Idea

     Count the total cost for n operations directly.

   - Technique

     Ad-hoc. Possibly try to count from a different way.

   - Binary Counter
     - Count per raw varies. Hard to sum up.
     - Instead count by columns.
     - i.e., count how many times ith bit is flipped.
     - Add the costs.
     #+BEGIN_QUOTE
     For a sequence of n increments:

     ith l.s.b. flipped $\lfloor{n/2^i}\rfloor$ times.

     \begin{align} \text{Total Cost}
     &= \sum_{i=0}^{\lfloor{\log_{2}n}\rfloor}{\lfloor{n/2^i}\rfloor} \\
     &\leq \sum_{i=0}^{\lfloor{\log_{2}n}\rfloor}{n/2^i} \\
     &\leq n\sum_{i=0}^{\infty}{1/2^i} \\
     &= 2n \end{align}

     Thus total cost = $O(n)$

     Amortized cost per insertion = $O(n)/n$ = $O(1)$
     #+END_QUOTE
*** [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::494][17-2]]
    |              | Insert    | Search    |
    | Sorted array | $O(n)$    | $O(logn)$ |
    | Linked List  | $O(1)$    | $O(n)$    |
    | BST          | $O(logn)$ | $O(logn)$ |
    #+BEGIN_EXAMPLE
    n = 13 = (1101)2

    A_0 = [10]
    A_1 = []
    A_2 = [4, 7, 9, 12]
    A_3 = [1, 3, 6, 8, 11, 15, 17, 20]
    #+END_EXAMPLE
    - Search

      $O(\log^2{n})$

    - Insert
      $O(\log{n})$

      #+BEGIN_EXAMPLE
        Insert 5

        A_0 = []
        A_1 = [5, 10]
        A_2 = [4, 7, 9, 12]
        A_3 = [1, 3, 6, 8, 11, 15, 17, 20]
      #+END_EXAMPLE
** Accounting Method
   - Data structure comes with a "bank account".
   - Every operation allotted a fixed $ cost (its amortized cost).
   - If actual cost less than allotted amount, deposit extra $'s into bank.
   - If actual cost more than allotted amount, withdraw from bank to pay for the
     operation.
   - Prove: Always have a non-negative balance.
   - Conclude: Sequence of n operations costs at most n times the amortized
     cost!
   - Binary Counter
     + Amortized Cost of flipping: 0 -> 1 = 2$

       Pay 1$ for operation, and put 1$ in bank account (earmarked to the newly
       set bit).

     + Amortized Cost of flipping: 1 -> 0 = 0$

       Withdraw from the bank to pay the operation.

     + Invariant

       Every 1 in the counter has 1$ earmarked for it in the bank account. So
       always have money to pay for the operation.

     + Finally

       Increment makes only one 0 -> 1 flip. So amortized cost of increment = 2.

** Potential Method
   - In this method, we associate a potential energy with every data structure.
   - Potential energy is “Potential to do damage”.
   - *Amortized cost = actual cost + new potential - old potential.*
   - i.e., Must pay to increase the potential of the data structure.
   - If operation has large actual cost but reduces the potential a lot, then
     amortized cost is low.
   - How to find potential

     *Look for what makes a data structure bad.*
*** Potential functions
    - Basic rules
      - Must always be non-negative.
      - Must start at zero.
      - Implies a sequence of n operations cost at most n times the amortized
        cost.

    - Proof:

      Suppose n operations modify data structure from $D_0$ to $D_1$ to...$D_n$.

      - Let $\Phi(D)$ be the potential of data structure $D$.
      - Let $c_i$ be actual cost of ith operation.
      - Let $\hat{c_i}$ be amortize cost of ith operation.
      - Then $\hat{c_i} = c_i + \Phi(D_i) - \Phi(D_{i-1})$
      - Summing we get:

        \begin{align}
        \sum_{i=1}^n{\hat{c_i}}
        &= \sum_{i=1}^n{c_i} + \Phi(D_n) - \Phi(D_0) \\
        &= \sum_{i=1}^n{c_i} + \Phi(D_n) \\
        &\geq \sum_{i=1}^n{c_i}
        \end{align}

*** Binary Counter
    - Data structure is bad if it has a lot of 1s in it
    - Let \Phi(Counter) = #1's in Counter
    - Potential increse on increment

      = #(0->1) flips - #(1->0) flips

      = 1 - #(1->0) flips

    - Thus amortized cost of increment

      = Actual cost + Potential increse

      = (1 + #(1 -> 0)) flips + (1 - #(1 -> 0)) flips

      = 2

    - Thus amortized cost = 2, and cost of n increment is at most 2n.
** Dynamic tables
   - Idea

     "Grow" table with system call to allocate more memory. Reinsert old items.

     #+BEGIN_QUOTE
     Sequence of n Inserts:

     Worst-cast cost = $\Theta(n)$

     Total cost << $n\Theta(n) = \Theta(n^2)$

     Let $c_i$ = cost of ith Insert
     = i if i-1 is exact power of 2, 1 otherwise
     #+END_QUOTE
   - Aggregate Analysis

     \begin{align}
     \text{Cost of n inserts}
     &= \sum_{i=1}^n{c_i} \\
     &\leq n + \sum_{j=1}^{\lg{n}}{2^j} \\
     &\leq 3n
     \end{align}

   - Accounting analysis
     - Charge each operation a fictitious amortized amount.
     - Amount not immediately used is stored in bank.
     - Later operations use bank reserve.
     - Balance must not go negative.

     #+BEGIN_QUOTE
     Charge $3 for ith Insert

     $1 pays for immediate Insert, $2 stored for later.
     #+END_QUOTE
   - Accounting v.s. Aggregate
     - Advantage of accounting over aggregate

       Each operation can be assigned a specific amortized cost.

       Note: Different amortized costs may work.

   - Expansion and Contraction
     - Inserts and Deletes
       - Table overflows => double
       - Table < 1/2 full -> halve (cause thrashing) -> 1/4
     - Accounting analysis

       $\hat{c_i} = \begin{cases}
       3 & \text{if Insert} \\
       2 & \text{if Delete} \end{cases}$

       Always can pay => n operations cost $O(n)$

     - Potential analysis 17.4-3
       - Stored work viewed as potential energy of data structure
       - Most flexible and powerful
       - Amortized costs upper bound *true* costs.
       - *Key*

         Find useful potential function

       - *Example*

         Table doubling (Insert only)

       - *Definition*

         $\Phi(D_i) = 2num_i - size_i = 2i - 2^{\lceil{\lg{i}}\rceil}$ (Assume
         $2^{\lceil{\lg{2}}\rceil} = 0$)

         - Note
           - $\Phi(D_0) = 0$
           - $\forall i, \Phi(D_i) \geq 0$

       - $\hat{c_i} = 3$ whenever $num_{i-1} \leq size_{i-1}$ or $num_{i-1} =
         size_{i-1}$
** [[https://en.wikipedia.org/wiki/Online_algorithm][Online algorithm - Wikipedia, the free encyclopedia]]
   - Ski Problem
   - The Stanford Professor’s Lost Car Problem
   - Paging Problem
   - ...
*** Lost car problem
    - [[https://en.wikipedia.org/wiki/Competitive_analysis_(online_algorithm)][Competitive analysis (online algorithm) - Wikipedia, the free encyclopedia]]
* [[skim:///Users/dsdshcym/Dropbox/CS/Algorithm/Slides/lec14-mtf.pdf::1][Competitive Analysis]]
** Self-organizing lists
** Move-to-front heuristic
** Competitive analysis of MTF
* DONE Homework #3
  CLOSED: [2016-04-09 Sat 19:12] SCHEDULED: <2016-04-09 Sat> DEADLINE: <2016-04-11 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-04-09 Sat 19:12]
  CLOCK: [2016-04-09 Sat 19:11]--[2016-04-09 Sat 19:12] =>  0:01
  :END:
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::298][11.4-4]]
   CLOSED: [2016-04-09 Sat 10:53]
   :LOGBOOK:
   - State "DONE"       from "TODO"       [2016-04-09 Sat 10:53]
  CLOCK: [2016-04-09 Sat 10:41]--[2016-04-09 Sat 10:53] =>  0:12
   :END:
   - Suppose $m$ and $h_2(k)$ have greatest common divisor $d \geq 1$ for key k
   - $m = ad$
   - $h_2(k) = bd$
   - $gcd(a, b) = 1$
   - Thus $a * h_2(k) = a * bd = b * ad = bm$
   - $a * h_2(k) \mod m = 0$
   - When search for key k, only
     - $h1(k) \mod m$
     - $(h1(k) + h_2(k)) \mod m$
     - $(h1(k) + 2h_2(k)) \mod m$
     - $\cdots$
     - $(h1(k) + (a - 1) * h_2(k)) \mod m$
     will be examed.
   - So this search only examines (1/d)th of the hash table before returning to
     slot $h_1(k)$
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::298][11.4-5]]
   CLOSED: [2016-04-09 Sat 11:02]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-09 Sat 11:02]
   CLOCK: [2016-04-09 Sat 10:53]--[2016-04-09 Sat 11:02] =>  0:09
   :END:
   - $\frac{1}{1-\alpha}=\frac{2}{\alpha}\ln{\frac{1}{1-\alpha}}$
   - $\alpha = 0.71533$
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::303][11.5-1]]
   CLOSED: [2016-04-09 Sat 11:24]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-09 Sat 11:24]
   CLOCK: [2016-04-09 Sat 11:14]--[2016-04-09 Sat 11:24] =>  0:10
   :END:
   \begin{align}
   p(n, m)
   &= \frac{m}{m} \cdot \frac{m-1}{m} \cdot \frac{m-2}{m} \cdots \cdot
   \frac{m-(n-1)}{m} \\
   &= 1 (1-\frac{1}{m}) (1-\frac{2}{m}) \cdots (1-\frac{n-1}{m}) \\
   &\leq 1 - \frac{1 + 2 + \cdots (n-1)}{m} \\
   &= 1- \frac{n(n-1)}{2m} \\
   &\leq e^{-n(n-1)/2m}
   \end{align}
** CANCELLED Preview Chapter 17
   CLOSED: [2016-04-07 Thu 16:03]
   :LOGBOOK:
   - State "CANCELLED"  from              [2016-04-07 Thu 16:03]
   :END:
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::483][17.3-3]]
   CLOSED: [2016-04-09 Sat 19:11]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-09 Sat 19:11]
   CLOCK: [2016-04-09 Sat 19:07]--[2016-04-09 Sat 19:11] =>  0:04
   CLOCK: [2016-04-09 Sat 11:24]--[2016-04-09 Sat 11:39] =>  0:15
   :END:
   - Let the potential function be $\Phi(D_i) = \sum_{k=1}^i \lg{k}$
   - For INSERT

     \begin{align}
     \hat{c_i}
     &= c_i + \Phi(D_i) + \Phi(D_{i-1}) \\
     &\leq \lg{i} + \sum_{k=1}^i{\lg{k}} - \sum_{k=1}^{i-1}{\lg{k}} \\
     &= 2\lg{i} \in O(\lg{n})
     \end{align}

   - For EXTRACT-MIN

     \begin{align}
     \hat{c_i}
     &= c_i + \Phi(D_i) + \Phi(D_{i-1}) \\
     &\leq \lg{i} + 1 + \sum_{k=1}^{i-1}{\lg{k}} - \sum_{k=1}^i{\lg{k}} \\
     &= 1 \in O(1)
     \end{align}

*** COMMENT [[https://parasol.tamu.edu/~welch/teaching/629.f03/hw2sol.pdf][hw2sol.pdf]]
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::484][17.3-7]]
   :LOGBOOK:
   CLOSED: [2016-04-09 Sat 14:39]
   - State "DONE"       from "NEXT"       [2016-04-09 Sat 14:39]
   CLOCK: [2016-04-09 Sat 14:23]--[2016-04-09 Sat 14:39] =>  0:16
   :END:
   - Use array
   - INSERT x

     Add x directly into array's end. This is an O(1) operation.

   - DELETE-LARGER-HALF

     Use quick-sort like k-th larget-element algorithm to find the median and
     delete the larger part. This is an O(m) operation.

   - Amortized time - Accounting method
     - Assume every element has 3$
     - INSERT cost 1$
     - Before a DELETE-LARGER-HALF operation, every element has 2$
     - When performing a DELETE-LARGER-HALF operation, every element pay 1$ for
       the whole O(m) operation, and removed elements gives their left 1 $ to the
       remain elements. So every remain elements still has 2 $.
     - Thus its Amortized time is O(m)
*** COMMENT [[http://www.myoops.org/cocw/mit/NR/rdonlyres/Electrical-Engineering-and-Computer-Science/6-046JIntroduction-to-AlgorithmsFall2001/C38BB16D-9B7A-4D84-BCB9-EDC20F17FC44/0/ps7sol.pdf][ps7sol.pdf]]
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::492][17.4-3]]
   CLOSED: [2016-04-09 Sat 15:23]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-09 Sat 15:23]
   CLOCK: [2016-04-09 Sat 14:58]--[2016-04-09 Sat 15:23] =>  0:25
   CLOCK: [2016-04-09 Sat 14:39]--[2016-04-09 Sat 14:48] =>  0:09
   :END:
   - First Case: $num_i \gt \frac{1}{3}size_{i-1}$

     - $c_i = 1$.

       We only need to delete one element

     \begin{align}
     \hat{c_i}
     &= c_i + \Phi_i - \Phi_{i-1} \\
     &= 1 + |2num_i - size_i| - |2num_{i-1} - size_{i-1}| \\
     &= 1 + |2num_i - size_i| - |2num_i - size_i + 2| \\
     &\leq 1 + |2num_i - size_i - 2num_i + size_i - 2| \\
     &= 1 + 2 = 3
     \end{align}

   - Second Case: Table is trancated and $num_i \lt \frac{1}{2}size_i$

     - $c_i = num_i + 1$.

       We need to delete one element and move the remaining num_i element to the
       new table.

     - $num_{i-1} = \frac{1}{3}size_{i-1} \lt \frac{1}{2}size_{i-1}$

     \begin{align}
     \hat{c_i}
     &= c_i + \Phi_i - \Phi_{i-1} \\
     &= c_i + size_i - 2num_i - (size_{i-1} - 2num_{i-1}) \\
     &= num_i + 1 + size_i - 2num_i - (\frac{3}{2}size_i - 2num_i - 2) \\
     &= num_i + 1 + 2 - \frac{1}{2}size_i \\
     &\lt 3
     \end{align}

   - Thus, The amortized cost of a TABLE-DELETE that uses this strategy is
     bounded above by a constant 3.
*** COMMENT [[https://www.cs.helsinki.fi/webfm_send/1481][1481]]
*** COMMENT [[http://www.sharecourse.net/sharecourse/upload/person/3085/files/Algorithm%2520HW11%2520Ch17-3%2520solution.pdf][Algorithm HW11 Ch17-3 solution.pdf]]
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::494][17-3]]
   CLOSED: [2016-04-09 Sat 19:05]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-09 Sat 19:05]
   CLOCK: [2016-04-09 Sat 18:37]--[2016-04-09 Sat 19:05] =>  0:28
   :END:
   1. 1/2-balanced tree algorithm
      1) Make an In-Order Traversal ($\Theta(x.size)$ time) for this tree. And
         record every node in an array of O(x.size) spaces.
      2) Re-build a 1/2-balanced tree by this array. ($\Theta(x.size)$ time)
   2. The height of an \alpha-balanced tree is $O(\log_{1/\alpha}n) =
      O(\lg{n})$. Thus, performing a search in an n-node \alpha-balanced binary
      search tree takes $O(\lg{n})$ worst-case time.
   3. $\Delta(x) \geq 0$ and $\Delta(x) = 0, \text{iff } \alpha = 1/2$
   4. $\hat{c_i} = c_i + \Phi(D_i) + \Phi(D_{i-1})$
      1. After rebuild the tree into a 1/2-balanced tree. $\Phi(D_i) = 0$
      2. We want $\hat{c_i}$ to be $O(1)$
      3. $c_i = m$
      4. $O(1) = m - \Phi(D_{i-1})$
      5. $\Phi(D_{i-1}) \geq m$
      6. Assume after an insertion, x's right subtree will break the
         \alpha-balanced restrict, which means $x.right.size \gt \alpha{m}$
      7. And $x.left.size + x.right.size = m - 1$
      8. $x.left.size \lt m - 1 - \alpha{m}$
      9. $\Delta(x) = x.right.size - x.left.size \gt \alpha{m} - (m - 1 -
         \alpha{m}) = 2\alpha{m} - m + 1$
      10. We want $m \leq c(2\alpha{m} - m + 1)$
      11. $c \geq \frac{m}{2\alpha{m} - m + 1} \gt \frac{1}{2\alpha - 1}$
   5. Rebuild an n-node tree is $O(n)$ amortized time. Inserting and Deleting is
      $O(\lg{n})$ amortized time.
*** COMMENT [[http://www.cs.nyu.edu/~khot/CSCI-GA.3520-001-2014/sol2+3.pdf][sol2+3.pdf]]
** TODO Preview Chapter 15
* DONE Homework #4
  CLOSED: [2016-04-23 Sat 10:55] SCHEDULED: <2016-04-23 Sat> DEADLINE: <2016-04-25 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-04-23 Sat 10:55]
  CLOCK: [2016-04-23 Sat 10:29]--[2016-04-23 Sat 10:30] =>  0:01
  :END:
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::418][15.4-6]]
   CLOSED: [2016-04-23 Sat 10:27]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-23 Sat 10:27]
   CLOCK: [2016-04-23 Sat 10:21]--[2016-04-23 Sat 10:27] =>  0:06
   :END:
   - Solution
     - Maintain an array that's monotonically increasing.
     - Test all numbers in the original array
       - If this number is larger than the last element in the candidate array
         - Add this number to the end
       - Else
         - Use binary search to find the first element in the candidate array
           that's larger than this number
         - Update this candidate using number
     - The final length of the candidate array is the length of the longest
       increasing subarray
   - Code (See [[https://leetcode.com/problems/longest-increasing-subsequence/][Longest Increasing Subsequence | LeetCode OJ]])
     #+BEGIN_SRC python
       class Solution(object):
           def lengthOfLIS(self, nums):
               """
               :type nums: List[int]
               :rtype: int
               """
               def binary_search(x, s):
                   N = len(s)
                   l, r = 0, N - 1
                   while 0 <= l < r < N:
                       mid = (l + r) >> 1
                       if s[mid] == x:
                           return mid
                       if s[mid] < x:
                           l = mid + 1
                       if s[mid] > x:
                           r = mid
                   return r

               s = []
               for x in nums:
                   if not s or x > s[-1]:
                       s.append(x)
                   else:
                       i = binary_search(x, s)
                       s[i] = min(s[i], x)
               return len(s)

       t = Solution()
       assert(t.lengthOfLIS([]) == 0)
       assert(t.lengthOfLIS([1]) == 1)
       assert(t.lengthOfLIS([10, 9, 2, 5, 3, 7, 101, 18]) == 4)
       assert(t.lengthOfLIS([10, 9, 2, 5, 3, 4]) == 3)
       assert(t.lengthOfLIS([1, 3, 6, 7, 9, 4, 10, 5, 6]) == 6)
       assert(t.lengthOfLIS([11, 12, 13, 14, 15, 6, 7, 8, 101, 18]) == 6)
       print("tests passed")
     #+END_SRC
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::427][15-5]]
   CLOSED: [2016-04-23 Sat 10:55]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-04-23 Sat 10:55]
   CLOCK: [2016-04-23 Sat 10:30]--[2016-04-23 Sat 10:55] =>  0:25
   :END:
*** Problem a
    - Solution
      - Let f[i][j] be the minimum cost to build z[1..j] using x[1..i]
      - At first, f[i][j] = +\infty for all possible i and j
      - Update. Using the minimum cost below to update f[i][j]
        - Copy ::
             if x[i] == y[j]: f[i-1][j-1] + cost(copy) else +\infty
        - Replace ::
             f[i-1][j-1] + cost(replace)
        - Delete ::
             f[i-1][j] + cost(delete)
        - Insert ::
             f[i][j-1] + cost(insert)
        - Twiddle ::
             if x[i-1] == y[j] and x[i] == y[j-1]: f[i-2][j-2] + cost(twiddle) else +\infty
        - Kill ::
             if j >= len(y): f[i][j-1] + cost(kill) else +\infty
      - Rebuild operation sequence
        - Using matrix f to rebuild the sequence, just like what we did in LCS
          problem
      - Time Complexity O(nm)
      - Space Complexity O(nm)
    - Code (See [[https://leetcode.com/problems/edit-distance/][Edit Distance | LeetCode OJ]])
      #+BEGIN_SRC python
        class Solution(object):
            def minDistance(self, word1, word2):
                """
                :type word1: str
                :type word2: str
                :rtype: int
                """
                len1, len2 = len(word1), len(word2)
                f = [[i+j for j in range(len2 + 1)] for i in range(len1 + 1)]

                for i in range(1, len1 + 1):
                    for j in range(1, len2 + 1):
                        f[i][j] = min(f[i - 1][j - 1],
                                        f[i - 1][j],
                                        f[i][j - 1]) + (word1[i - 1] != word2[j - 1])

                return f[len1][len2]

        t = Solution()
        assert(t.minDistance("sea", "eat") == 2)
        print("tests passed")
      #+END_SRC
*** Problem b
    - We can see inserting a space to x as inserting the character from y into
      x, and inserting a space to y as deleting deleting the character from x
      - Thus, both costs of insert and delete are -2
    - Cost(replace) = -1
    - Cost(Copy) = +1
    - Both costs of kill and twiddle are +\infty
    - Then using the edit_distance algorithm we can solve the optimal alignment
      problem
* Dynamic Programming
  - Divide & Conquer: break up into smaller problems
  - Dynamic Programming: solve *all* smaller problems but only reuse optimal
    subproblem solutions
** Weighted Interval Scheduling
   - $Job_i[s_i, f_i]$
   - $weight w_i$
   - Compatible: $[s_i, f_i] \cap [s_j, f_j] = \varnothing$
   - Goal: $\max{\sum{w_i}}$
   - DP solution
     - Notation:
       - Lable jobs by finishing time

         $f_1 \leq f_2 \leq \cdots \leq f_n$

       - p(j) = largest index i < j such that job i is compatible with j
       - OPT(j) = value of optimal solution to the subproblem consisting of job
         requests 1, 2, ..., j
     - $OPT(j) = \begin{cases}
       \max\{OPT(j-1), OPT(p(j)) + w_j\} & j > 0\\
       0 & j = 0\\
       \end{cases}$
     - Recursive calls (top-down)
     - Memoization
       - Store results of each subproblem in a cache
       - lookup as needed
     - Iterative (bottom-up)
** [[skim:///Users/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture8.pdf::5][Matrix Chain Multiplication]]
** [[https://leetcode.com/problems/edit-distance/][Edit Distance | LeetCode OJ]]
** [[skim:///Users/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture8.pdf::14][Longest common subsequence]]
* DONE Homework #5
  CLOSED: [2016-05-08 Sun 18:50] DEADLINE: <2016-05-09 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-05-08 Sun 18:50]
  CLOCK: [2016-05-08 Sun 14:21]--[2016-05-08 Sun 14:27] =>  0:06
  :END:
** NEXT [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::468][16-2]]
   :LOGBOOK:
   CLOCK: [2016-05-08 Sun 15:18]--[2016-05-08 Sun 15:22] =>  0:04
   CLOCK: [2016-05-08 Sun 14:27]--[2016-05-08 Sun 14:46] =>  0:19
   :END:
   1) Minimize average completion time
      - Algorithm ::
           Sort tasks using processing time and run tasks that have less
           processing time first
      - Prove ::
        - $\text{Total Completion Time} = \sum_{i=1}^n c_i$
        - $c_i = \sum{j=1}^i p_j$
        - $\text{Total Completion Time} = \sum_{i=1}^n {(n-i+1) * p_i}$
        - It's obvious that a non-decreasing p_i list can lead to the minimum
          Total Completion Time.
   2) Allow preemption and have release time
      - Algorithm ::
        1. Sort tasks using release time.
        2. Scan tasks from small release time to high release time.
        3. Maintain a small top heap. Everytime a task is released:
           1. Choose the minimum remain time task using the heap to run
           2. Add the new task or the old running task into the heap again
        4. Loop until all tasks are done
      - Prove ::
      - Running Time ::
           O(nlogn)
*** COMMENT [[https://sites.google.com/site/ahmednausheen/assignment-2][Assignment 2 - ahmednausheen]]
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::605][21-3]]
   CLOSED: [2016-05-08 Sun 15:44]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-05-08 Sun 15:44]
   CLOCK: [2016-05-08 Sun 15:22]--[2016-05-08 Sun 15:43] =>  0:21
   :END:
   1. Line 10 is executed only if u.color == BLACK and v.color == BLACK. So that
      it will only executed when u and v are both visited and will not be
      executed again.
   2. Consider u's ancestors and u's siblings
      1. Every u's ancestor holds a set and is the ancestor of this set.
      2. Every u's sibling and every node that are lower than u is in the set
         whose ancestor is u's ancestor.
      3. Plus the set u is in now.
      4. Thus the number of sets equals the depth of u in T.
   3. When Line 10 is executed, v is visited before u. Using question 2's
      conclusion:
      1. If v is u's ancestor, then FIND-SET(v).ancestor == v
      2. If v is u's sibling or lower than u, then FIND-SET(v).ancestor == u's
         ancestor
      3. Thus FIND-SET(v).ancestor is the LCA of u and v
   4. Running Time

      O(n|P|)
** DONE [[skim:///Users/dsdshcym/Dropbox/Docs/Algorithms/Introduction%20to%20Algorithms%203rd.pdf::659][23-1]]
   CLOSED: [2016-05-08 Sun 18:50]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-05-08 Sun 18:50]
   CLOCK: [2016-05-08 Sun 18:23]--[2016-05-08 Sun 18:50] =>  0:27
   :END:
   1. Since all edge weights are distinct. There is a unique minimum spanning tree.

      But there might be more than one second-best minimum spanning tree, since
      there might be combinations like 2 + 5 = 3 + 4
   2. T must has |V|-1 edges. And T' must has at least one edge different than T.
      1. If T' only has one different edge, then it's the case this problem want
         to prove.
      2. Else if T' has more than one different edges, we can replace one of
         this edges using a edge from T, to get a better "second MST"
   3. Use BFS

      #+BEGIN_SRC python
        def bfs(G, T, w):
            for u in G.V:
                for v in G.V:
                    max[u][v] = 0
                queue = []
                queue.append(u)
                while queue:
                    x = queue.pop(0)
                    for v in G.adjcent[x]:
                        if x == u or w(x, v) > max[u][x]:
                            max[u][v] = w(x, v)
                        else:
                            max[u][v] = max[u][x]
                        queue.append(v)
            return max
      #+END_SRC
   4. Use conclusions in 2 and 3
      1. Build the minimum spanning tree
      2. Compute the max table using the MST
      3. Find the minimum w(max[u][v]) - w(u, v), T' = T - {max[u][v]} \cup {(u,
         v)}
*** COMMENT [[http://www-bcf.usc.edu/~shanghua/teaching/Spring2010/public_html/files/HW2_Solutions_A.pdf][http://www-bcf.usc.edu/~shanghua/teaching/Spring2010/public_html/files/HW2_Solutions_A.pdf]]
* DONE Homework #6
  CLOSED: [2016-05-23 Mon 16:26] DEADLINE: <2016-05-23 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-05-23 Mon 16:26]
  :END:
** TODO 26.2-11
   First we construct a directed graph $G^*$ from current undirected graph $G$
   as we can replace each undirected edge $(u, v)$ with directed edge $(u, v)$
   and $(v, u)$ both with the weight equal to $1$. If we use $f^*(u, v)$ to
   denote the max flow value from $u$ to $v$ then we claim that the edge
   connectivity can be computed as $$c^*=min_{u\neq v}{f^*(u, v)}$$ Then the
   edge connectivity of $G$ can be computed on at most $|V|$ flow networks each
   with $O(V)$ nodes and $O(E)$ edges.


   Suppose $k$ is the edge connectivity of $G$ then $S$ is the set of $k$ edges
   to remove so that $G$ would be disconnected into two sub-graphs $G_1$ and
   $G_2$. Assume $u \in G_1, v \in G_2$ then the value $f^*(u, v)$ can be
   computed by this algorithm. Since the max-flow min-cut theorem, $f*(u, v)$
   equals the min cut size between the pair $(u, v)$, which is at most $k$ since
   $S$ disconnects $u$ and $v$. Therefore we have $$c^* \leq f^*(u, v)\leq k$$

   However, $c^*\geq k$ since if not that would suggest a cut size smaller than
   $k$ contradicting to the connectivity definition. Therefore, $c^* = k$ and
   our proof is complete.
** TODO 26-1
   1. We simply split each vertex $v$ to two vertexes $v_{in}, v_{out}$ and add
      two directed edges $(v_{out}, v_{in}), (v_{in}, v_{out})$ with the
      capacity of the vertex and different direction between them. For each of
      the previous edges $(u, v)$ we change the edge to $(u_{out}, v_{in})$.
      Then the problem is reduced to an ordinary maximum-flow problem on a flow
      network with $2|V|$ vertexes and $|E|+|V|$ edges.
   2. We construct a special source vertex $S$ connected to all $m$ starting
      vertexes with one directed edge with the weight of 1. Then we can
      construct a special sink vertex $T$ and link the $4n-4$ boundary vertexes
      to $T$ with one directed edge with the weight of 1. Then we add edges
      between all vertexes in the original graph in the following way: for an
      undirected edge $(u, v)$ we add two directed edges with different
      directions and the weight of 1. After the process, we split all node as in
      (a) and then run ordinary max flow algorithm on the network.
** TODO 26-5
   1. Cutting all edges will definitely split source $s$ and sink $t$ to
      different sub-graphs and the capacity of cutting all edges is no more than
      $C|E|$.
   2. Just ignore the edges whose capacity less than $K$ when finding an
      augmenting path. It takes $O(V + E)$ time.
   3. Since when $K = 1$, the procedure ~Max-Flow-By-Scaling(G, s, t)~ is the
      typical ~Ford-Fulkerson~ algorithm. Since the ~Ford-Fulkerson~ algorithm
      returns a maximum flow, therefore, ~Max-Flow-By-Scaling(G, s, t)~ returns
      a maximum flow.
   4. Since there are at most $|E|$ edges and each time line 4 is executed, the
      capacity of the residual network $G_f$ is at most $2K$. Thus, the capacity
      of a minimum cut of the residual network $G_f$ is at most $|E| \times 2K =
      2K|E|$
   5. By part $\bf{d}$, the capacity of a minimum cut of the residual network
      $G_f$ is at most $2K|E|$ each time line 4 is executed, i.e. the maximum
      flow of $G_f$ is at most $2K|E|$. And each time the inner while loop finds
      an augmenting path of capacity at least $K$, the flow increases by at
      least $K$.

      Thus, the inner while loop of lines 5-6 executes $O(2K|E|) / K = O(E)$
      times for each value of $K$.
   6. By above arguments, we can easily obtain the running time of the procedure
      ~Max-Flow-By-Scaling~ is $O(E^2\log{C})$
** TODO 26-6
   1. Since $P$ is an augmenting path with respect to $M$, and the edges in $P$
      that belong to $M$ is one less than the edges that not belong to $M$.
      Therefore, $|M \oplus P| = |M| + 1$

      Since $P_1, P_2, \cdots, P_k$ are vertex-disjoint augmenting paths with
      respect to $M$, so $M \oplus (P_1 \cup P_2 \cup \cdots \cup P_k) = |M| +
      k$

   2. Since for all matching, every vertex's degree is at most 1, so every
      vertex in the graph $G' = (V, M \oplus M^{*})$ has degree at most 2.

      Therefore, there are only simple paths or cycles in $G'$.

      And edges in each such simple path or cycle belong alternately to $M$ or
      $M^{*}$, since each vertex can be only included by one edge in a matching.

      Since $|M| \leq |M^{*}|$, then let $P = M - M \cap M^{*}$ and $P^{*} =
      M^{*} - M \cap M^{*}$. We have $|M^{*}| - |M| = |P^{*}| - |P|$, $P^{*}
      \cap P = \emptyset$ and $M \oplus M^{*} = P \cup P^{*}$

      For the graph $G'$, in the worst case, there is a augmenting path
      including all edges of $P$ and $|P| + 1$ edges of $P^{*}$. Therefore, $M
      \oplus M^{*}$ contains $|P^{*}| - (|P| + 1) + 1 = |P^{*}| - |P|
      = |M^{*}| - |M|$ vertex-disjoint augmenting paths with respect to $M$.

      Thus, $M \oplus M^{*}$ contains at least $|M^{*}| - |M|$ vertex-disjoint
      augmenting paths with respect to $M$

   3. Since $P$ is vertex-disjoint from $P_1, P_2, \cdots, P_k$, so $M' = M
      \oplus (P_1 \cup P_2 \cup \cdots \cup P_k)$ does not affect the augmenting
      path $M$. Therefore, $P$ is also an augmenting path with respect to $M$.

      And since $\{P_1, P_2, \cdots, P_k\}$ is a maximal set of vertex-disjoint
      augmenting paths of the shortest length $l$, it implies that $|P| > l$

   4. It's easy to obtain $A = (P_1 \cup P_2 \cup \cdots \cup P_k) \oplus P$
      from the property of the operation symmetric difference $\oplus$

      Since $(M \oplus M') \oplus P = M \oplus (M' \oplus P)$, then let $M'' =
      M' \oplus P$, so $M''$ is also a matching and $|M''| = |M| + k + 1$. By
      part $\bf{b}$, $A$ contains at least $|M''| - |M| = |M| + k + 1 - |M| =
      k + 1$ vertex-disjoint augmenting paths with respect to $M$. Thus $|A|
      \geq (k + 1)l$

      Therefore, $P$ has more than $l$ edges

   5. Since the augmenting path with respect to $M$ has $l$ edges, so we there
      are at most $|V|/(l + 1)$ augmenting paths. And the matching increases 1
      for each augmenting. Therefore, the maximum matching is at most
      $|M| + |V|/(l + 1)$

   6. When after iteration $\sqrt{|V|}$ times, the length of the augmenting path
      is at least $\sqrt{|V|}$ and the $M$ can grow at most $|V /
      (\sqrt{|V|} + 1) < \sqrt{|V|}$. Thus, the number of $\bf{repeat}$ loop
      iterations in the algorithm is at most $2\sqrt{|V|}$

   7. By using DFS, the total running time of ~Hopcroft-Karp~ is $O(\sqrt{V}E)$
** TODO 补充 1
   给定网络，设计多项式时间算法，判定网络上是否有唯一的最小割

   Firstly we run max flow algorithm on the network. For each directed edge $(u,
   v)$ in the residual graph, assume $(u, v)$ is the vertex pair denoted and $w$
   is the maximum capacity on that edge, if the flow on that edge is $f$ then we
   reduce the edge's capacity by $f$ and add a reversed arc $(v, u)$ with weight
   $f$. Then we run ~DFS~ or ~BFS~ from $S$ and $T$ to travel through all edges
   with positive capacity and see if we can reach each of the vertexes from $S$
   or from each of the vertexes to $T$. If all vertexes are reached or reached
   from, there's only one solution. If not, there are multiple solutions.
** TODO 补充 2
   给定所有边权为 1 的网络，给定常数 k

   设计多项式算法，删除 k 条边，让最大流尽可能小

   Firstly we run max flow algorithm on the network. We can pick up $S=\{v \in
   V:v\text{ is reachable from }s\text{ in the residual network}\}, T = \{(v, w)
   \in E:v \in S, w \notin S\}$ Therefore, $(S, V-S)$ is a minimum $(s, t)$-cut,
   and re can remove any $k$ edges from $T$ so that according to the min-cut
   max-flow theorem thevalue of the maximum in the modified graph will be
   $value(f)-k$, this is optimal.
** Print Algorithm Homework
   :LOGBOOK:
   CLOCK: [2016-05-23 Mon 12:31]--[2016-05-23 Mon 12:45] =>  0:14
   :END:
* Flow Network
** Fort-Fulkerson Method
*** 4 Improvements
** Edmonds-Karp Analysis
** Flow Decomposition
** [[https://en.wikipedia.org/wiki/Dinic%2527s_algorithm][Dinic's algorithm - Wikipedia, the free encyclopedia]]
* DONE Homework #7 [5/10]
  CLOSED: [2016-06-06 Mon 21:52] DEADLINE: <2016-06-06 Mon>
  :LOGBOOK:
  - State "DONE"       from "TODO"       [2016-06-06 Mon 21:52]
  CLOCK: [2016-06-05 Sun 13:59]--[2016-06-05 Sun 14:00] =>  0:01
  CLOCK: [2016-06-05 Sun 11:02]--[2016-06-05 Sun 11:04] =>  0:02
  CLOCK: [2016-06-04 Sat 14:10]--[2016-06-04 Sat 14:20] =>  0:10
  CLOCK: [2016-06-04 Sat 13:46]--[2016-06-04 Sat 13:50] =>  0:04
  CLOCK: [2016-06-04 Sat 13:38]--[2016-06-04 Sat 13:46] =>  0:08
  :END:
** TODO 34.4-7 :: 2-SAT
*** COMMENT https://cseweb.ucsd.edu/classes/sp13/cse200-a/handouts/lec-06-0417.pdf
    - We build a directed Graph $G(V, E)$,
      - $V = \{x_1, \urcorner{x_1}, \dots, x_n, \urcorner{x_n}}$
      - For every clause $(l_i, l_j)$, we build 2 edges $\urcorner{l_i} -> l_j$
        and $\urcorner{l_j} -> l_i$
    - We find a strongly connected components S subgraph in G.
      - If S has no circles and contains all literals. Then we have a solution.
** DONE 34.5-1
   CLOSED: [2016-06-05 Sun 10:49]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-06-05 Sun 10:49]
   CLOCK: [2016-06-05 Sun 10:47]--[2016-06-05 Sun 10:49] =>  0:02
   CLOCK: [2016-06-04 Sat 14:34]--[2016-06-04 Sat 14:51] =>  0:17
   CLOCK: [2016-06-04 Sat 14:20]--[2016-06-04 Sat 14:21] =>  0:01
   :END:
   1. First we prove that $\text{SUBGRAPH-ISOMORPHISM}$ is in NP
      1) Assume the nodes of each graph are numbered $1, 2, \dots, |G|$
      2) Let $x$ be a witness, namely a list of nodes $i_1, i_2, \dots, i_n$
         where $n = |G_1|$
      3) Verify that $|G_1|$ is isomorphic to a subgraph of $G_2$ now means
         verifying that the subgraph induced by the node list $x$ is equal to
         $G_1$. This can be done by:
         + For each $i_k, i_l$ verify that $(i_k, i_l) \in E_1$ iff $(k, l) \in
           E_2$
         + Since there are $O(n^2)$ such pairs, the check takes polynomial time.
      4) Thus $\text{SUBGRAPH-ISOMORPHISM}$ is in NP
   2. Then, we show that $\text{SUBGRAPH-ISOMORPHISM}$ is $\text{NP-hard}$.
      We show this by reducing $\text{CLIQUE}$ to $\text{SUBGRAPH-ISOMORPHISM}$.
      1) Let $(G, k)$ be an instance of clique where we want to determine
         whether the graph $G$ contains a clique of size $k$.
      2) We create the instance of $\text{SUBGRAPH-ISOMORPHISM}$ $(G, G_k)$,
         where $G_k$ is the complete graph with $k$ nodes.
      3) We show that these two instances are equal
         1) If $G$ has a k-clique, then $G$ has the complete k-graph as
            subgraph, and the instace $(G, G_k)$ is also a yes-instance.
         2) If $G$ has $G_k$ as subgraph, then it has a k-clique as subgraph,
            and hence $(G, k)$ is a yes-instance of $\text{CLIQUE}$
*** COMMENT http://www.nada.kth.se/~marten/AlgoKomp/2003/ovn5.pdf
** DONE 34.5-5
   CLOSED: [2016-06-05 Sun 13:59]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-06-05 Sun 13:59]
   CLOCK: [2016-06-05 Sun 13:26]--[2016-06-05 Sun 13:59] =>  0:33
   CLOCK: [2016-06-05 Sun 11:04]--[2016-06-05 Sun 11:05] =>  0:01
   :END:
   1. First we prove that $\text{set-partition problem}$ is in $\text{NP}$
      1) Let $S$ be an instace set where we want to determine whether or not
         there exists a half partition.
      2) Let $A$ be a set of numbers.
      3) We can build $\bar{A} = S - A$ in polynomial time.
      4) We can verify that $\sum_{x \in A} x = \sum_{x \in \bar{A}} x$ in
         polynomial time.
      5) Thus $\text{set-partition problem}$ is in $\text{NP}$
   2. Then, we show that $\text{Subset sum problem}$, which is a $\text{NPC}$
      problem, can be reduced to $\text{set-partition problem}$.
      1) Let $(L, t)$ be a instance of $\text{Subset sum problem}$. Where $L$ is
         a multiset of numbers, and $t$ is the target sum.
      2) Let $s = \sum{L}$ and $L' = L \cup \{s - 2t\}$
      3) Note that $s' = \sum{L'} = 2s - 2t$
         1) If there is a partition of $L'$ ${H_1, H_2}$, $s-2t \ in H_1,
            \sum{H_1} = \sum{H_2} = s'/2 = s - t$
         2) Then $\sum{H_1 - {s-2t}} = (s - t) - (s - 2t) = t$, and $H_1 -
            {s-2t}$ is a subset of $L$
      4) Thus $\text{set-partition problem}$ is $\text{NP-hard}$
*** COMMENT https://web.njit.edu/~marvin/cs341/hw/hwsoln13.pdf
** DONE 34.5-7
   CLOSED: [2016-06-05 Sun 11:02]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-06-05 Sun 11:02]
   CLOCK: [2016-06-05 Sun 10:49]--[2016-06-05 Sun 11:02] =>  0:13
   :END:
   1. First we prove that $\text{LONGEST-SIMPLE-CYCLE}$ is in $\text{NP}$.
      1) Let $(G, k)$ be an instance where we want to determine whether or not
         there exists a cycle of length k.
      2) Let $x$ be a list of nodes.
      3) Verify that $x$ is indeed a cycle, and no vertex is in $x$ more than once
         and that the length of $x$ is k or greater can be done in polynomial time.
      4) Thus $\text{LONGEST-SIMPLE-CYCLE}$ is in $\text{NP}$
   2. Then, we show that $\text{LONGEST-SIMPLE-CYCLE}$ is $\text{NP-hard}$ by
      reducing $\text{HAMILTONIAN-CYCLE}$ to $\text{LONGEST-SIMPLE-CYCLE}$.
      1) Let $G$ be an instance of $\text{HAMILTONIAN-CYCLE}$, $(G, |G|)$ be an
         instance of $\text{LONGEST-SIMPLE-CYCLE}$.
      2) It's clear that $G$ has a Hamiltonian cycle exactly when $G$ has a cycle
         of length $|G|$.
      3) Hence $\text{LONGEST-SIMPLE-CYCLE}$ is $\text{NP-hard}$
*** COMMENT http://www.nada.kth.se/~marten/AlgoKomp/2003/ovn5.pdf
** DONE 34.5-8
   CLOSED: [2016-06-05 Sun 14:26]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-06-05 Sun 14:26]
   CLOCK: [2016-06-05 Sun 14:05]--[2016-06-05 Sun 14:26] =>  0:21
   CLOCK: [2016-06-05 Sun 14:00]--[2016-06-05 Sun 14:01] =>  0:01
   :END:
   1. First we prove that $\text{half 3-CNF problem}$ is in $\text{NP}$
      1) Let $\phi$ be an instance formula of the problem
      2) Let $x$ be a list of the value of the variables in the formula
      3) We can check the values of all the clauses and see if there are exactly
         half 1s and half 0s in polynomial time.
      4) Thus $\text{half 3-CNF problem}$ is in $\text{NP}$
   2. Then we prove that $\text{half 3-CNF problem}$ is $\text{NP-hard}$ by
      reducing $\text{3-CNF SAT problem}$ to $\text{half 3-CNF problem}$
      1) Let $\phi$ be an instance formula of the $\text{half 3-CNF problem}$.
      2) Assume $\phi$ has $m$ clauses.
      3) We build a $\phi' = \phi \wedge (p \vee \urcorner{p} \vee q) * m \wedge
         (p \vee q \vee r) * 2m$ as an input of $\text{half 3-CNF problem}$
      4) Note that there are m clauses $(p \vee \urcorner{p} \vee q)$ in $\phi'$
         which are always true. And there are 2m clauses $(p \vee q \vee r)$ are
         always true or always false.
      5) If there is a solution for $\phi'$, $(p \vee q \vee r)$ must be false.
         And all m clauses in $\phi$ must be true.
         - This solution can also be a solution for $\phi$
      6) Thus $\text{half 3-CNF problem}$ is $\text{NP-hard}$
** DONE [[pdfview:/home/dsdshcym/Dropbox/CS/Algorithm/Slides/lecture15.pdf::17][Fact 1, Fact 2]]
   CLOSED: [2016-06-04 Sat 14:10]
   :LOGBOOK:
   - State "DONE"       from "NEXT"       [2016-06-04 Sat 14:10]
   CLOCK: [2016-06-04 Sat 13:50]--[2016-06-04 Sat 14:10] =>  0:20
   :END:
   - According to the definition of P,
     - A problem $\Pi \in P$, if there is a poly time algorithm $V(.)$ such that
       for any input $x$:
       - $\Pi(x) = \text{YES}$ iff $V(x) = \text{YES}$
   - According to the definition of Reduction,
     - $\Pi'$ is poly time reducible to $\Pi$ ($\Pi' \leq \Pi$) iff there is a
       poly time function $f$ that maps inputs $x'$ of $\Pi'$ into inputs $x$ of
       $\Pi$, such that for any $x'$
       - $\Pi'(x') = \Pi(f(x'))$
   - If $\Pi \in P$ and $\Pi' \leq \Pi$
     - We have a poly time function $f$ that maps inputs $x'$ of $\Pi'$ into
       inputs $x$ of $\Pi$, such that for any $x'$
       - $\Pi'(x') = \Pi(f(x'))$
     - and a poly time algorithm $V(.)$ such that for any input $x$ of $\Pi$:
       - $\Pi(x) = \text{YES}$ iff $V(x) = \text{YES}$
     - So that for any $x'$ of $\Pi'$
       - $\Pi'(x') = \Pi(f(x')) = V(f(x'))$
       - $\Pi'(x') = \text{YES}$ iff $V(f(x')) = \text{YES}$
     - In other words, we now have a poly time algorithm $V'(.) = V(f(.))$ such
       that for any input $x'$:
       - $\Pi'(x) = \text{YES}$ iff $V'(x) = \text{YES}$
     - So $\Pi' \in P$
   - Fact 2's prove is almost the same.
** TODO COMMENT 34-1 :: IS
** TODO COMMENT 34-3 :: Coloring
** NEXT 35.1-3
   :LOGBOOK:
   CLOCK: [2016-06-05 Sun 14:26]--[2016-06-05 Sun 14:41] =>  0:15
   :END:
   - Consider a bibartite graph with left part L and right part R such that L
     has 5 vertices of degrees (5, 5, 5, 5, 5) and R has 11 vertices of degrees
     (5, 4, 4, 3, 2, 2, 1, 1, 1, 1, 1). Clearly there exists a vertex-cover of
     size 5 (the left vertices).
   - The idea is to show that the proposed algorithm chooses all the vertices on
     the right part, resulting in the approximation ratio of 11/5 > 2.
   - After choosing the first vertex in R, the degrees on L decrease to (4, 4,
     4, 4, 4).
   - After choosing the second vertex in R, the degrees on L decrease to (4, 3,
     3, 3, 3).
   - After choosing the third vertex in R, the degrees on L decrease to (3, 3,
     2, 2, 2).
   - After choosing the fourth vertex in R, the degrees on L decrease to (2, 2,
     2, 2, 1).
   - After choosing the fifth vertex in R, the degrees on L decrease to (2, 2,
     1, 1, 1).
   - After choosing the sixth vertex in R, the degrees on L decrease to (1, 1,
     1, 1, 1).
   - Now the algorithm still has to choose 5 more vertices.
*** COMMENT https://www.cs.helsinki.fi/webfm_send/1499
** NEXT 35-1
   :LOGBOOK:
   CLOCK: [2016-06-05 Sun 15:04]--[2016-06-05 Sun 15:18] =>  0:14
   :END:
   Bin-packing (BP) decision problem: Given a finite set S of objects, each with
   a size in (0,1), and a bound K, is it possible to pack all the objects into
   at most K bins, where each bin has size 1? (No breaking of objects allowed!)

   Subset-sum (SS) decision problem: Given a finite set S of natural numbers and
   a "target" natural number t, is there a subset of S whose elements sum to t?

   Set-partition (SP) decision problem: Given a finite set S of natural numbers,
   is there a partition of S into two (exhaustive and disjoint) subsets such
   that the sum of the elements in one subset is the same as the sum of those in
   the other?

   (a) We'll do this in steps: first, show SS is reducible to SP; then show SP
   is reducible to BP.

   SS reducible to SP: Let s_1, ..., s_n, t be any SS input. Transform it into
   an SP input s_1, ..., s_n, 2S-t, S+t, where S is the sum of s_1 through s_n.
   Note that for the SP problem, we are looking for a subset whose elements sum
   to 2S (since the entire set of inputs sums to 4S).

   If a subset of s_1, ..., s_n that sums to t exists, then that same set of
   elements, together with 2S-t sums to 2S, and thus the SP input has a
   partition.

   If a partition of the SP input exists, then the elements 2S-t and S+t must be
   on different sides of the partition. In this case, the other elements on the
   side of the partition containing 2S-t sum to t, and these elements show that
   the SS input has a subset summing to t.

   SP reducible to BP: Let s_1, ..., s_n be any SP input. Transform it into a BP
   input with objects whose sizes are s_1/(S/2), ..., s_n/(S/2), where S is the
   sum of s_1 through s_n, and with number of bins equal to 2.

   If a partition of the SP input exists, then each side of the partition sums
   to S/2, so in the BP input, the corresponding objects' sizes sum to
   (S/2)/(S/2) = 1. Thus 2 bins suffice for the BP input.

   If 2 bins suffice for the BP input, then the sizes of the objects in each bin
   sum to at most 1. Thus the corresponding elements in the SP input sum to at
   most S/2. Since S is the sum of all the elements in the SP input, there must
   be two bins and each one must have sizes that sum to exactly 1. Thus the
   corresponding elements in the SP input sum to exactly S/2, and we have a
   partition.

   (b) Number of bins must be at least ceiling(S), since otherwise there
   wouldn't be room for all the objects.

   (c) first-fit leaves at most one bin less than half full: Suppose two bins
   are less than half full. Before allocating the second of these bins, the
   first of these two bins would have been filled with the object(s) in the
   second bin.

   (d) This worst-case scenario happens if each object is just over 1/2 in size.
   Then each one goes in a separate bin, but almost half of each bin is wasted.
   To be more formal, suppose in contradiction, that there is case in which the
   number of bins is more than ceiling(2*S). Then there must be at least two
   bins that are less than half full (otherwise the sum of the sizes would
   exceed S, but S is *defined* to be the sum of the sizes). This contradicts
   part (c).

   (e) Approximation ratio of 2 for first-fit follows from (b) and (d).

   (f) To implement first-fit:

   for each object (in arbitrary order of size) do scan through the currently
   allocated bins until finding one with enough space left if one isn't found
   then allocate a new (empty) bin put the object in the bin found (or the new
   one) endfor

   Time: in the worst case, each object goes in its own bin, so if there are n
   objects, then there are n bins. Iteration i of the for loop requires checking
   i-1 bins. So the total time is O(n^2).
*** COMMENT http://faculty.cs.tamu.edu/welch/teaching/311.s04/hw8sol.txt
