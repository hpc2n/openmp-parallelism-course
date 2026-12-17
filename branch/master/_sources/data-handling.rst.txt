Data for Parallel Regions
=========================

.. objectives::
    
    - **Data:**

      - What is private data
      - What is shared data
      - How to control which is which

    - **Race conditions:**

      - Basic constructs to avoid data races



Shared & Private Data
^^^^^^^^^^^^^^^^^^^^^

**Private and Shared Data Concepts**


In a parallel region, data can be either shared or private.

*Shared Data*


- Every thread can access the same memory location (potential for conflict)
- Value remains unchanged on entry to parallel region
- Value survives after end of parallel region

*Private Data*


- Each thread has its own private copy
- Normally uninitialized at the beginning of parallel region
- Contents typically lost when parallel region finishes

.. note::
   In a shared memory architecture, shared data resides in the main memory accessible by all processors, while 
   each thread maintains its own private data copy.

.. figure:: img/sm_3.png
    :align: center
    :scale: 30%

Controlling Data Sharing
------------------------

For data declared before the start of a parallel region:

- Use the ``shared`` clause to declare a data structure as shared.
- Use the ``private`` clause to declare a data structure as private.

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         int a, b;
         a = 5;
         #pragma omp parallel \
             shared(a) private(b)
         {
             b = a + omp_get_thread_num();
             printf("%i\n", b);
         }

   .. tab:: Fortran

      .. code-block:: fortran

         integer :: a=5, b
         !$omp parallel &
         !$omp shared(a) private(b)
             b = a + omp_get_thread_num()
             print *, "result=", b
         !$omp end parallel

In both examples, ``a`` is shared among all threads, while ``b`` is private to each thread.

Private Data
~~~~~~~~~~~~

Private data is typically used for control variables, including:

- Thread identification
- Loop indices
- Variables internal to the algorithm

**Default Private Variables**

Most variables declared inside a parallel region are private by default:

- Variables declared inside the block (C/C++)
- Variables in a subroutine/function called from inside a parallel region

**Exceptions**

The following are **not** private by default:

- ``static`` (C/C++) or ``save`` (Fortran) variables
- File-scope variables (C/C++) or ``COMMON`` blocks (Fortran)
- Variables passed by reference inherit their data-sharing attribute

.. warning::

   In Fortran, special care is needed with ``COMMON`` and ``EQUIVALENCE`` statements.

**Example: Memory Movements for Private Data**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         int b;
         b = 5;
         #pragma omp parallel private(b)
         {
             b = omp_get_thread_num();
             b += 3;
         }

   .. tab:: Fortran

      .. code-block:: fortran

         integer :: b
         b = 5
         !$OMP parallel &
         !$OMP private(b)
             b = omp_get_thread_num()
             b = b + 3
         !$OMP end parallel

**Memory Layout**

.. code-block:: text

   Main Memory: b = 5
   Thread 0: b = 0 → b = 3
   Thread 1: b = 1 → b = 4
   Thread 2: b = 2 → b = 5
   Thread 3: b = 3 → b = 6
   Main Memory: b = 5

.. note::

   Each thread has its own copy of ``b``, and changes do not affect the original value in main memory.

Shared Data
~~~~~~~~~~~

- Majority of the data in parallel programs
- Typically large data structures (e.g., arrays)

**Properties**

- Keeps its value on entry to a parallel region
- Keeps its value on exit from a parallel region
- Every thread can access (read and/or write) the data

**Safety Considerations**

**Safe scenario:**

- Multiple threads only read the data

**Dangerous scenario:**

- Multiple threads access the same memory location
- At least one of these accesses is a write
- This easily results in a **race condition**

**Example: Vector Initialization**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         const int vleng = 120;
         int vect[vleng], myNum, start, fin, i;
         #pragma omp parallel shared(vect) \
             private(myNum, start, fin, i)
         {
             myNum = vleng / omp_get_num_threads();
             start = omp_get_thread_num() * myNum;
             fin = start + myNum;
             for (i = start; i < fin; i++)
                 vect[i] = 4 * i;  // threads write different elements
         }

   .. tab:: Fortran

      .. code-block:: fortran

         integer, parameter :: vleng = 120
         integer :: vect(vleng), myNum, start, fin, i
         !$omp parallel shared(vect) &
         !$omp private(myNum, start, fin, i)
             myNum = vleng / omp_get_num_threads()
             start = 1 + omp_get_thread_num() * myNum
             fin = (omp_get_thread_num() + 1) * myNum
             do i = start, fin
                 vect(i) = 4 * i  ! threads write different elements
             enddo
         !$omp end parallel

Mathematical notation: :math:`v_i = 4i`

.. note::

   This is safe because each thread writes to different elements of the shared array.

**Example: Write Conflict for Shared Data**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         int a, b;
         a = 5;
         #pragma omp parallel shared(a, b)
         {
             b = a + omp_get_thread_num();
             printf("updated\n");
             printf("my b: %i\n", b);
         }

   .. tab:: Fortran

      .. code-block:: fortran

         integer :: a, b
         a = 5
         !$OMP parallel &
         !$OMP shared(a, b)
             b = a + omp_get_thread_num()
             print *, "updated"
             print *, "my b:", b
         !$OMP end parallel

**Memory Behavior**

.. code-block:: text

   Main Memory: a = 5
   All threads read: a = 5
   Thread 0: b = 5
   Thread 1: b = 6
   Thread 2: b = 7
   Thread 3: b = 8
   Final b value: RANDOM (could be 5, 6, 7, or 8)

.. warning::

   - The final ``b`` value is unpredictable.
   - Individual threads might print ``b`` before it has its final value.
   - This is a **race condition**.

.. dropdown:: Interesting: memory addresses of shared and private variables
   :color: warning

   The behavior of the memory addresses for the shared and private variables can be illustrated with
   the following example:

   .. code-block:: c

      #include <stdio.h>
      #include <omp.h>

      int main(void)
      {
         int a = 42;
         int b = 100;

         printf("Before: &a=%p &b=%p  a=%d b=%d\n", (void *)&a, (void *)&b, a, b);

         #pragma omp parallel num_threads(4) shared(a) private(b)
         {
            int tid = omp_get_thread_num();
            // each thread initializes its private copy of b
            b = tid * 10;

            #pragma omp critical
            {
                  printf("Thread %d: &a=%p  &b=%p  a=%d b=%d\n",
                        tid, (void *)&a, (void *)&b, a, b);
            }
         }

         printf("After: a=%d b=%d\n", a, b);

         return 0;
      }

   An output using 4 threads of this code is:

   .. code-block:: text

      Before: &a=0x7fff19ffdc80 &b=0x7fff19ffdc84  a=42 b=100
      Thread 3: &a=0x7fff19ffdc80  &b=0x8eb09bfcdec  a=42 b=30
      Thread 1: &a=0x7fff19ffdc80  &b=0x8eb09ffedec  a=42 b=10
      Thread 2: &a=0x7fff19ffdc80  &b=0x8eb09dfddec  a=42 b=20
      Thread 0: &a=0x7fff19ffdc80  &b=0x7fff19ffdc2c  a=42 b=0
      After: a=42 b=100

   Here, we can see that the memory address of the shared variable is the same 
   while those of the threads are different for the private variable.

   Note that in C/C++ one can manually access the memory addresses of variables even
   in a parallel region and modify them for the different threads. This is not supported in OpenMP,
   where one needs to stick to the standard directives and functions provided by the standard.


Default Clause
~~~~~~~~~~~~~~

The ``default`` clause can be used on a parallel or task construct to determine data sharing of implicitly determined variables.

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         default(shared | none)

   .. tab:: Fortran

      .. code-block:: c

         default(shared | none | private | firstprivate)

For parallel constructs, if no ``default`` clause is supplied, ``default(shared)`` applies.

**Recommendation**

.. important::

   Using ``default(none)`` is typically a good idea!

   With ``default(none)``, variables accessed in the parallel region that require explicit data-sharing attributes must be declared as ``shared``, ``private``, etc.

Fixing Data Races
~~~~~~~~~~~~~~~~~

OpenMP provides several constructs to avoid data races:

- ``barrier`` — synchronization point
- ``critical`` — mutual exclusion region
- ``atomic`` — lightweight protection for simple operations

.. note::

   These constructs impact code performance, but we have no interest in "fast garbage"!

Barrier and Synchronization
~~~~~~~~~~~~~~~~~~~~~~~~~~~

**The Barrier Construct**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         #pragma omp barrier

   .. tab:: Fortran

      .. code-block:: fortran

         !$omp barrier

**Behavior**

- All threads wait for the last one to arrive at the barrier.
- Registers are flushed to the memory system.
- All threads must have the barrier in their line of execution.

.. warning::

   If not all threads reach the barrier, a **deadlock** will occur!

.. figure:: img/barrier.png
   :align: center
   :scale: 70%

**Example: Data Race in Matrix Transpose**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         #pragma omp parallel default(none) \
             private(mysize, tid, i, j) shared(matrix, mtrans)
         {
             tid = omp_get_thread_num();
             mysize = nsize / omp_get_num_threads();
             for (i = tid*mysize; i < (tid+1)*mysize; i++)
                 for (j = 0; j < nsize; j++)
                     matrix[i][j] = 1000.0 * j + i;
             #pragma omp barrier
             for (i = tid*mysize; i < (tid+1)*mysize; i++)
                 for (j = 0; j < nsize; j++)
                     mtrans[i][j] = matrix[j][i];
         }

   .. tab:: Fortran

      .. code-block:: fortran

         !$omp parallel default(none) &
         !$omp private(mysize, tid, i, j) shared(matrix, mtrans)
             tid = omp_get_thread_num()
             mysize = nsize / omp_get_num_threads()
             do j = 1 + tid*mysize, (tid+1)*mysize
                 do i = 1, nsize
                     matrix(i,j) = 1000.0 * j + i
                 enddo
             enddo
             !$omp barrier
             do j = 1 + tid*mysize, (tid+1)*mysize
                 do i = 1, nsize
                     mtrans(i,j) = matrix(j,i)
                 enddo
             enddo
         !$omp end parallel

.. note::

   The barrier ensures that all threads complete writing to ``matrix`` before any thread begins reading from it for the transpose operation.

Critical Regions
~~~~~~~~~~~~~~~~

Critical regions protect updates of shared memory locations by ensuring only one thread executes the critical region at a time.

**Syntax**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         #pragma omp critical (name)
         {
             code-block
         }

   .. tab:: Fortran

      .. code-block:: fortran

         !$omp critical (name)
             code-block
         !$omp end critical (name)

- **Name is optional:**

  - If named: only one thread at a time in regions with the same name.
  - If unnamed: only one thread at a time in unnamed regions.

- Implies a register flush at entrance and exit
- Useful to execute non-thread-safe functions
- Performance penalty due to serialization

**Example: Use of a Critical Region**

Computing a sum with a critical section:

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         sum = 0.0;
         #pragma omp parallel default(none) \
             shared(sum) private(tid, cont)
         {
             tid = omp_get_thread_num();
             cont = func(tid);
             #pragma omp critical (exp_up)
             {
                 sum += cont;
                 printf("%i: c=%f s=%f\n", tid, cont, sum);
             }
         }

   .. tab:: Fortran

      .. code-block:: fortran

         sum = 0.0_dpr
         !$omp parallel default(none) &
         !$omp shared(sum) private(tid, cont)
             tid = omp_get_thread_num()
             cont = func(tid)
             !$omp critical (exp_up)
                 sum = sum + cont
                 print *, tid, ": c=", cont, " s=", sum
             !$omp end critical (exp_up)
         !$omp end parallel

Mathematical notation: :math:`\sum_{k=0}^{n-1} e^k`

.. note::

   The critical region ensures that only one thread updates ``sum`` at a time, preventing race conditions.

Atomic Operations
~~~~~~~~~~~~~~~~~

``atomic`` is a lightweight alternative to ``critical`` for simple cases.

- Works with simple statements only
- Can use special hardware instructions if they exist
- Flushes the "protected" variable on entry and exit
- Much more efficient than ``critical`` for simple operations

**Versions (from OpenMP 3.1)**

Four different versions:

- ``read`` — atomic read operation
- ``write`` — atomic write operation
- ``update`` — atomic update operation
- ``capture`` — atomic update with capture of old/new value

**OpenMP 4.0 Enhancement**

Adding ``seq_cst`` to an atomic operation strengthens memory ordering:

- Important for controlling instruction reordering
- Example use case: implementing a lock

Atomic Read
^^^^^^^^^^^

Protects only the reading of a scalar intrinsic variable.

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         #pragma omp atomic read
         v = x;

   .. tab:: Fortran

      .. code-block:: fortran

         !$omp atomic read
         v = x

- Protects only the reading of scalar variable ``x``
- Flushes ``x`` on entry and exit

Atomic Write
^^^^^^^^^^^^

Protects only the writing of a scalar intrinsic variable.

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         #pragma omp atomic write
         x = expr;

      **Example Expressions**

      .. code-block:: c

         x = 5;
         x = v;
         x = func(a);

   .. tab:: Fortran

      .. code-block:: fortran

         !$omp atomic write
         x = expr

.. warning::

   - Protects only the writing of ``x``.
   - Does not protect evaluation of ``expr`` on the right-hand side.
   - Flushes ``x`` on entry and exit.

Atomic Update
^^^^^^^^^^^^^

Protects the update of a variable in simple arithmetic operations.

.. note::

   ``atomic update`` was the only atomic operation prior to OpenMP 3.1. The ``update`` keyword is optional for backward compatibility.

- Only protects the update of the variable, not function calls on the right-hand side
- Works with simple statements only
- Can use special hardware instructions if available
- Flushes the updated variable on entry and exit

**Syntax, Examples and Allowed Operations**

.. tabs::

   .. tab:: C/C++

      **Basic Update Expressions**

      .. code-block:: c

         x += func(a);
         x = x + func(a);

      **Atomic Update Examples**

      .. code-block:: c

         #pragma omp atomic update
         x++;
         #pragma omp atomic update
         x += f(a);

      **Allowed Operations**

      .. code-block:: c

         x binop= expr;
         x++;
         ++x;
         x--;
         --x;
         x = x binop expr;

      Where:

      - ``x`` is an lvalue, scalar.
      - ``binop`` is one of: ``+``, ``*``, ``-``, ``/``, ``&``, ``^``, ``|``, ``<<``, ``>>``.

   .. tab:: Fortran

      **Examples**

      .. code-block:: fortran

         !$omp atomic update
         x = x + 1
         !$omp atomic update
         x = x + f(a)

      **Allowed Operations**

      .. code-block:: fortran

         x = x operator expr
         x = expr operator x
         x = intr_proc(x, expr_list)
         x = intr_proc(expr_list, x)

      Where:

      - ``x`` is scalar and of intrinsic type.
      - ``operator`` is one of: ``+``, ``*``, ``-``, ``/``, ``.AND.``, ``.OR.``, ``.EQV.``, ``.NEQV.``.
      - ``intr_proc`` is one of: ``MAX``, ``MIN``, ``IAND``, ``IOR``, ``IEOR``.

.. warning::

   The evaluation of ``f(a)`` (or ``func(a)``) is **not** protected by an atomic update. Use ``critical`` if protection is needed!

**Example: Vector Norm**

.. tabs::

   .. tab:: C/C++

      .. code-block:: c

         norm = 0.0;
         #pragma omp parallel default(none) \
             shared(vect, norm) private(myNum, i, lNorm)
         {
             lNorm = 0.0;
             myNum = vleng / omp_get_num_threads();  // local size
             for (i = myNum * omp_get_thread_num();
                  i < myNum * (1 + omp_get_thread_num()); i++)
                 lNorm += vect[i] * vect[i];
             #pragma omp atomic update
             norm += lNorm;
         }  // synchronize at end parallel
         norm = sqrt(norm);

   .. tab:: Fortran

      .. code-block:: fortran

         norm = 0.0D0
         !$omp parallel default(none) &
         !$omp shared(vect, norm) private(myNum, i, lNorm)
             lNorm = 0.0D0
             myNum = vleng / omp_get_num_threads()  ! local size
             do i = 1 + myNum * omp_get_thread_num(), &
                     myNum * (1 + omp_get_thread_num())
                 lNorm = lNorm + vect(i) * vect(i)
             enddo
             !$omp atomic update
             norm = norm + lNorm
         !$omp end parallel
         norm = sqrt(norm)

Mathematical notation: :math:`\sqrt{\sum_i v(i) \cdot v(i)}`

.. note::

   Each thread computes a local sum (``lNorm``), then atomically adds it to the global ``norm``.

Atomic Capture
^^^^^^^^^^^^^^

Atomic capture allows you to:

- Update a shared variable atomically
- Keep a thread-private copy of **either** (but not both):

  - The old value before update
  - The new value after update

Restrictions apply to the allowed statement forms.

.. tabs::

   .. tab:: C/C++

      **Syntax**

      .. code-block:: c

         #pragma omp atomic capture
         statement_or_structured_block

      **Allowed Statements (OpenMP 4.0)**

      .. code-block:: c

         v = x++;
         v = x--;
         v = ++x;
         v = --x;
         v = x binop= expr;
         v = x = x binop expr;
         v = x = expr binop x;

      **Allowed Structured Blocks**

      .. code-block:: c

         {v = x; x binop= expr;}
         {x binop= expr; v = x;}
         {v = x; x = x binop expr;}
         {v = x; x = expr binop x;}
         {x = x binop expr; v = x;}
         {x = expr binop x; v = x;}
         {v = x; x = expr;}
         {v = x; x++;}
         {v = x; ++x;}
         {++x; v = x;}
         {x++; v = x;}
         {v = x; x--;}
         {v = x; --x;}
         {--x; v = x;}
         {x--; v = x;}

      **Example**

      .. code-block:: c

         #pragma omp atomic capture
         {
             v = x;      // v gets the OLD value
             x += 5;     // then x is updated
         }

      Without **atomic capture**, two separate operations could lead to a race condition:

      .. code-block:: c

         // WRONG - race condition!
         #pragma omp atomic read
         v = x;
         #pragma omp atomic update
         x += 5;
         // Another thread could modify x between these two operations!

   .. tab:: Fortran

      **Syntax Form 1**

      .. code-block:: fortran

         !$omp atomic capture
             update-statement
             capture-statement
         !$omp end atomic

      **Syntax Form 2**

      .. code-block:: fortran

         !$omp atomic capture
             capture-statement
             update-statement
         !$omp end atomic

      **Allowed Update Statements**

      .. code-block:: fortran

         x = x operator expr
         x = expr operator x
         x = intr_proc(x, expr_list)
         x = intr_proc(expr_list, x)


.. challenge::

    Monitor the race condition in the following code:   

    .. code-block:: c
        :linenos:

        // On cluster Kebnekaise
        // ml foss
        // export OMP_NUM_THREADS=4 
        // gcc -O3 -march=native -fopenmp -o test.x 3-codestructure-openmp.c -lm 
        #include <stdio.h>
        #ifdef _OPENMP
        #include <omp.h>
        #endif

        int main()
        {

        int var1, var2, var3;   // Three variables
        var1 = 1;
        var2 = 2;
        var3 = 3;

        #pragma omp parallel private(var1,var2) shared(var3)
            {
            
        #ifdef _OPENMP
            printf("var1 =  %i , var2 = %i , var3 = %i \n",var1,var2,var3);
            var1 = 10;
            var2 = 20;
            var3 = omp_get_thread_num();    // RACE CONDITION!!
        #else
            printf("Serial code!\n");
        #endif
            }
        
            printf("var1 =  %i , var2 = %i , var3 = %i \n");

        return 0;
        }

.. challenge::

    Repair the race condition in the previous code for *var3* and set this variable with the number of threads available.

.. solution::

    .. code-block:: c
        :linenos:

        // On cluster Kebnekaise
        // ml foss
        // export OMP_NUM_THREADS=4 
        // gcc -O3 -march=native -fopenmp -o test.x 3-codestructure-openmp.c -lm 
        #include <stdio.h>
        #ifdef _OPENMP
        #include <omp.h>
        #endif

        int main()
        {

        int var1, var2, var3;   // Three variables
        var1 = 1;
        var2 = 2;
        var3 = 3;

        #pragma omp parallel private(var1,var2) shared(var3)
            {
            
        #ifdef _OPENMP
            printf("var1 =  %i , var2 = %i , var3 = %i \n",var1,var2,var3);
            var1 = 10;
            var2 = 20;
            #pragma omp atomic write
            var3 = omp_get_thread_num();    // RACE CONDITION REPAIRED!!
            printf("In parallel region var1 =  %i , var2 = %i , var3 = %i \n",var1,var2,var3);
        #else
            printf("Serial code!\n");
        #endif
            }
        
            printf("var1 =  %i , var2 = %i , var3 = %i \n");

        return 0;
        }

.. challenge::

    Use the *atomic* operation to update a variable *counter* that counts the available number of threads in a parallel region.

.. solution::

    .. code-block:: c
        :linenos:

        // On cluster Kebnekaise
        // ml foss
        // export OMP_NUM_THREADS=1 
        // gcc -O3 -march=native -fopenmp -o test.x 10a-atomic-openmp.c -lm 
        #include <stdio.h>
        #include <omp.h>

        int main() {
            int counter = 0;  // Shared variable to be updated by threads

            #pragma omp parallel num_threads(4)
            {
                int thread_id = omp_get_thread_num();

                // safely increment the counter with the atomic 
                #pragma omp atomic
                counter++;

                printf("Thread %d incremented counter to %d\n", thread_id, counter);
            }

            printf("Counter value: %d\n", counter);

            return 0;
        }



Summary
^^^^^^^

This guide covered the following OpenMP concepts:

**Data Management:**

- Private data: each thread has its own copy
- Shared data: accessible by all threads
- Controlling data attributes with clauses

**Preventing Race Conditions:**

- ``barrier``: synchronization point for all threads
- ``critical``: mutual exclusion for code regions
- ``atomic``: lightweight protection for simple operations
  
  - ``read``, ``write``, ``update``, ``capture``

**Parallelization Strategies:**

- Examples demonstrated various approaches to parallel data management
- Techniques for avoiding data races while maintaining performance