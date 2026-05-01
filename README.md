package javaproject;
import java.util.*;

class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isEnd;
}

class Trie {
    TrieNode root = new TrieNode();

    void insert(String word) {
        TrieNode curr = root;
        for (char ch : word.toLowerCase().toCharArray()) {
            int index = ch - 'a';
            if (curr.children[index] == null) {
                curr.children[index] = new TrieNode();
            }
            curr = curr.children[index];
        }
        curr.isEnd = true;
    }

    boolean search(String word) {
        TrieNode curr = root;
        for (char ch : word.toLowerCase().toCharArray()) {
            int index = ch - 'a';
            if (curr.children[index] == null) {
                return false;
            }
            curr = curr.children[index];
        }
        return curr.isEnd;
    }
}

public class Main1 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Trie trie = new Trie();

        trie.insert("java");
        trie.insert("class");
        trie.insert("object");
        trie.insert("inheritance");

        System.out.print("Enter your answer: ");
        String input = sc.nextLine();

        if (trie.search(input)) {
            System.out.println("Correct Answer ✅");
        } else {
            System.out.println("Wrong Answer ❌");
        }

        sc.close();
    }
}
