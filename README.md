# EyOD4
package Ordenamiento;

import java.util.Arrays;
import java.util.Random;


public class BinarySearchTest {

    
    public static void main(String[] args) {
        


        int size = 1_000_000;
        int[] data = new int[size];
        Random random = new Random();

        for (int i = 0; i < size; i++) {
            data[i] = random.nextInt(1_000_000);
        }

        Arrays.sort(data);

        int target = data[random.nextInt(size)];

        long start = System.currentTimeMillis();
        int index = Arrays.binarySearch(data, target);
        long end = System.currentTimeMillis();

        System.out.println("Target encontrado en posición: " + index);
        System.out.println("Búsqueda binaria terminó en: " + (end - start) + " ms");
    }
}
