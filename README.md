import time
import random

# Ask user how many numbers to generate
amount = int(input("Enter how many random numbers you want to generate: "))

def standard_bubble_sort():
    nlist = [random.randint(0, 1000) for _ in range(amount)]

    print("\nStandard Bubble Sort:")
    print("Original List:", nlist)

    start = time.time()

    n = len(nlist) - 1
    index = 0

    for index in range(0, n):
        for index in range(0, n):
            if (nlist[index] > nlist[index+1]):
                temp = nlist[index]
                nlist[index] = nlist[index+1]
                nlist[index+1] = temp

    end = time.time()
    print("Standard Bubble Sort Time:", end - start, "seconds")


def advanced_bubble_sort():
    nlist = [random.randint(0, 1000) for _ in range(amount)]

    print("\nAdvanced Bubble Sort:")
    print("Original List:", nlist)

    start = time.time()

    n = len(nlist) - 1
    index = 0
    swapped = True

    while swapped:
        swapped = False
        for index in range(0, n):
            if (nlist[index] > nlist[index+1]):
                temp = nlist[index]
                nlist[index] = nlist[index+1]
                nlist[index+1] = temp
                swapped = True

    end = time.time()
    print("Advanced Bubble Sort Time:", end - start, "seconds")


def elite_bubble_sort():
    nlist = [random.randint(0, 1000) for _ in range(amount)]

    print("\nElite Bubble Sort:")
    print("Original List:", nlist)

    start = time.time()

    n = len(nlist) - 1
    index = 0
    swapped = True

    while swapped:
        swapped = False
        for index in range(0, n):
            if (nlist[index] > nlist[index+1]):
                temp = nlist[index]
                nlist[index] = nlist[index+1]
                nlist[index+1] = temp
                swapped = True
        n = n - 1

    end = time.time()
    print("Elite Bubble Sort Time:", end - start, "seconds")


def quicksort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[0]
    left = []
    equal = []
    right = []

    for num in arr:
        if num < pivot:
            left.append(num)
        elif num == pivot:
            equal.append(num)
        else:
            right.append(num)

    return quicksort(left) + equal + quicksort(right)


def run_quicksort():
    numbers = [random.randint(0, 1000) for _ in range(amount)]

    print("\nQuickSort:")
    print("Original List:", numbers)

    start = time.time()
    quicksort(numbers)
    end = time.time()

    print("QuickSort Time:", end - start, "seconds")


standard_bubble_sort()
advanced_bubble_sort()
elite_bubble_sort()
run_quicksort()
