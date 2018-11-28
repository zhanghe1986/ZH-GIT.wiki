package main

import "fmt"

type Books struct {
	title string
	author string
	subject string
}


func max(num1, num2 int) int {
	var result int = 0
	if (num1 > num2) {
		result = num1
	} else {
		result = num2
	}
	return result
}

func point() {
	var ptr *int
	if (ptr != nil) {
		fmt.Println("ptr is not nil")
	} else {
		fmt.Println("ptr is nil")
	}
}

func array() {
	var n[10] int
	var i int
	for i = 0; i < 10; i++ {
		n[i] = i
	}
	for i = 0; i < 10; i++ {
		fmt.Printf("%d ", n[i])
	}
	fmt.Printf("\n")
}


func mapFunction() {
	contryAndCapitalMap := make(map[string]string)
	contryAndCapitalMap["china"] = "北京"
	contryAndCapitalMap["japan"] = "东京"

	for contry := range contryAndCapitalMap {
		fmt.Println(contry, contryAndCapitalMap[contry])
	}
}


func main() {
	fmt.Println("Hello, World!")
	book := Books{title:"GO", author:"zh", subject:"GGO"}
	fmt.Println(book.subject)
	result := max(6, 7)
	fmt.Printf("result:%d\n", result)
	point()
	array()
	mapFunction()
}