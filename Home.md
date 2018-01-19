Welcome to the min_heapify wiki!
def min_heapify(a, n, i):
	"""
	After every iteration root is minimum
	"""
	smallest = i
	l = 2 * i + 1
	r = 2 * i + 2

	print(i, l, r)

	if l < n and a[l] < a[i]:
		smallest = l

	if r < n and a[r] < a[smallest]:
		smallest = r

	if smallest != i:
		a[i], a[smallest] = a[smallest], a[i]
		min_heapify(a, n, smallest)


def heap_sort(a):
	n = len(a)
	#Heapify to find least element
	for i in range(n, -1, -1):
		min_heapify(a, n, i)

	#Heapifies from leaf to root
	for i in range(n - 1, 0, -1):
		a[i], a[0] = a[0], a[i]
		min_heapify(a, i, 0)


if __name__ == '__main__':
	while True:
		a = list(map(int, input().split(' ')))
		heap_sort(a)
		print(a)