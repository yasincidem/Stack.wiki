### Stack
![](https://www.tutorialspoint.com/data_structures_algorithms/images/stack_representation.jpg)

## Examples
* Stacks of plates
* Trains
* Vending Machines
* Expression Evaluation
* Matching delimiters
* Navigating a maze
* Map coloring
* Many more examples

## Representations
Wrapper around a built-in list object
Array-based, bounded or expandable (All operations in Θ(1) except search and access)

http://cs.lmu.edu/~ray/images/arraystack.gif

Linked (All operations in Θ(1) except search and access)

http://cs.lmu.edu/~ray/images/linkedstack.gif

## Stacks in Java

The Java Core API has a stack class in the package java.util but you should avoid it since it subclasses Vector and thus has a bunch of non-stack operations (this is a major design flaw in the library), and it is (perhaps unnecessarily) synchronized making it slow (though always thread-safe).

Regardless, you should learn how to build a stack ADT from scratch, because:

* This is the only way for you to really learn how stacks work
* You need coding practice, especially with linked structures
* You need to know how to code things up when you find yourself in a very restrictive environment that doesn't have a collections library.


## The Trivial Wrapper Implementation

One way to make our own stack is to make a wrapper around the existing LinkedList class.
`

    public class SimpleStack implements Stack {
       private LinkedList<Object> list = new LinkedList<Object>();

       public void push(Object item) {list.addFirst(item);} //push()
       public Object pop() {return list.removeFirst();}  //pop()
       public Object peek() {return list.getFirst();} //peek()
       public int size() {return list.size();}
       public boolean isEmpty() {return list.isEmpty();}
    }

`
This is a common design pattern and all developers are expected to know how to do this. Terminology associated with this technique:

* "The stack wraps the list"
* "The list is being adapted to use in a stack context"
* "The stack delegates to the list"
* "The list interface is being narrowed to that of a stack"