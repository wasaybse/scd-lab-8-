Write a program that takes integer array, double array and float array. Make a generic function that performs subtraction on array element:
Example: 	input intArray = [5, 7, 3, 9, 19]
		Output intArray = [2, -4, 6, 10]

    public class Wasay1155 {
    public static <T extends Number> void subtractArray(T[] arr) {
        System.out.print("Output: [");
        for (int i = 0; i < arr.length - 1; i++) {
            double result = arr[i + 1].doubleValue() - arr[i].doubleValue();
            if (result % 1 == 0)
                System.out.print((int) result);
            else
                System.out.print(result);

            if (i < arr.length - 2)
                System.out.print(", ");
        }
        System.out.println("]");
    }
    public static void main(String[] args) {
        Integer[] intArray = {5, 7, 3, 9, 19};
        System.out.println("Integer Array:");
        subtractArray(intArray);
        Double[] doubleArray = {5.5, 7.0, 3.2, 9.8};
        System.out.println("\nDouble Array:");
        subtractArray(doubleArray);
        Float[] floatArray = {4.5f, 2.2f, 9.1f, 1.0f};
        System.out.println("\nFloat Array:");
        subtractArray(floatArray);
    }
}
