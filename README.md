1.import java.util.Scanner;
import java.util.Arrays;

public class exp31 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String name;
        System.out.println("enter any string:");
        name = sc.next();
        char arr[] = name.toCharArray();
        char c = name.charAt(0);
        for (int i = 1; i < arr.length; i++) {
            if (c == arr[i]) {
                arr[i] = '$';
            }
        }
        String r_str = Arrays.toString(arr);
        String rv = r_str.replace(',', ' ');
        String sr = rv.replace('[', ' ');
        String re = sr.replace(']', ' ');
        System.out.println("the replaced string:" + re);
        sc.close();
    }
}
2.import java.util.Scanner;

public class LongestShortestWord {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter a paragraph:");
        String input = sc.nextLine();
        String[] words = input.split("\\s+");
        String longest = words[0];
        String shortest = words[0];
        for (String word : words) {
            if (word.length() > longest.length()) {
                longest = word;
            }
            if (word.length() < shortest.length()) {
                shortest = word;
            }
        }
        System.out.println("Longest Word: " + longest + " - " + longest.length() + " Characters");
        System.out.println("Shortest Word: " + shortest + " - " + shortest.length() + " Characters");
        sc.close();
    }
