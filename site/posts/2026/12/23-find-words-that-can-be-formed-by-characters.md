---
title: "Find Words That Can Be Formed by Characters"
date: 2026-12-23 19:36:00 +8
tags: [LeetCode]
#spell-checker: disable
---

> LeetCode 題目: [1160. Find Words That Can Be Formed by Characters](https://leetcode.com/problems/find-words-that-can-be-formed-by-characters/description/)

**My solution:**

```js
/**
 * @param {string[]} words
 * @param {string} chars
 * @return {number}
 */
let countCharacters = (words, chars) => {
    let map = new Map(), sum = 0;
    for(let i=0; i<chars.length; i++) map.has(chars[i]) ? map.set(chars[i], map.get(chars[i])+1) : map.set(chars[i], 1);
    let checkChar = word => {
        let clonedMap = structuredClone(map);
        for(char of word) {
            if(!clonedMap.get(char)) return false;
            clonedMap.set(char, clonedMap.get(char)-1);
        }
        return true;
    }
    for(let i=0; i<words.length; i++){
        if(checkChar(words[i])) sum += words[i].length;
    }
    return sum;
};
```