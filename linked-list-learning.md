# Linked List Exercise in C - Complete Learning Tracker

## Overview
This document tracks my learning progress for the **Linked List Exercise** using C Programming.

**Goal:** Implement operations on a singly linked list: create from file, print, insert (sorted), delete, and save.

**Files:**
- `record.txt` (input data)
- `LinkedListIncomplete.c` (code with blanks to fill)

---

## Node Structure
```c
typedef struct record {
    char name[20];
    int score;
    struct record *next;
} Node;
```

---

## Key Concepts Learned

### 1. malloc() - Dynamic Memory Allocation
- **Purpose:** Allocate memory for a new node at runtime
- **Syntax:** `pNewRecord = (Node*)malloc(sizeof(Node));`
- **Analogy:** Renting a new box/apartment
- **Status:** ✅ Understood

### 2. free() - Memory Deallocation
- **Purpose:** Release memory to prevent memory leaks
- **Syntax:** `free(pNode);`
- **When:** After deleting a node
- **Status:** ✅ Understood

### 3. strcpy() - String Copy
- **Purpose:** Copy string from source to destination
- **Syntax:** `strcpy(pNewRecord->name, stuRecord.name);`
- **Status:** ✅ Understood

### 4. Format Specifiers ("%s%d")
- `%s` → reads a string (name)
- `%d` → reads an integer (score)
- **Used with:** `fscanf()` (file) and `scanf()` (user input)
- **Status:** ✅ Understood

### 5. File I/O
- `fopen(fileName, "r")` → open for reading
- `fopen(fileName, "w")` → open for writing
- `fclose(fp)` → close file
- **Status:** ✅ Understood

### 6. EOF (End of File)
- `fscanf(...) != EOF` → "keep reading while there is data"
- **Status:** ✅ Understood

---

## Completed Functions

### ✅ 1. printLinkedList
```c
void printLinkedList(Node* pHead)
{
    Node *pNode = pHead;
    while (pNode != NULL) {
        printf("%s %d\n", pNode->name, pNode->score);
        pNode = pNode->next;  // Move to next node
    }
}
```
- **Purpose:** Traverse and print all records
- **Key Line:** `pNode = pNode->next;` (advances pointer)
- **Status:** ✅ COMPLETE

### ✅ 2. createList
```c
Node* createList(char fileName[])
{
    FILE *fp;
    Node stuRecord;
    Node *pNewRecord, *pNode, *pHead = NULL;
    
    fp = fopen(fileName, "r");
    if (fp == NULL) return NULL;
    
    while (fscanf(fp, "%s%d", stuRecord.name, &stuRecord.score) != EOF) {
        pNewRecord = (Node*)malloc(sizeof(Node));
        strcpy(pNewRecord->name, stuRecord.name);      // Copy name
        pNewRecord->score = stuRecord.score;            // Copy score
        pNewRecord->next = NULL;
        
        if (pHead == NULL)
            pHead = pNewRecord;  // First node
        else
            pNode->next = pNewRecord;  // Add to end
        
        pNode = pNewRecord;  // Update tail pointer
    }
    
    fclose(fp);
    return pHead;
}
```
- **Purpose:** Read records from file and build linked list
- **Status:** ✅ COMPLETE

---

## Functions To Do

### 🔲 3. insertARecord (In Progress)
**Requirements:**
- Maintain **descending order by score**
- Reject duplicate names
- May change head if new record has highest score

**Blanks to Fill:**
- Line 113: `pNode2 = __________` → `pNode1`
- Line 114: `pNode1 = __________` → `pNode1->next`
- Line 118: `pNewRecord->next = __________` → `pHead`
- Line 119: `pHead = __________` → `pNewRecord`
- Line 122: `___________ -> next = pNewRecord;` → `pNode2`
- Line 123: `pNewRecord -> next = __________` → `pNode1`

### 🔲 4. deleteARecord (Not Started)
**Requirements:**
- Find node by name
- Update links (handle head deletion case)
- Call `free()` on deleted node

**Blanks to Fill:**
- Line 135: Add condition to check name match
- Line 143: Update head if deleting head node
- Line 145: Update middle node's link
- Line 147: Free the deleted node

### 🔲 5. saveLinkedList (Not Started)
**Requirements:**
- Traverse the list
- Write each record to `new_record.txt`
- Format: name and score, same as `record.txt`

---

## Common Issues Fixed

### ❌ Issue: Nested Function in main()
- **Problem:** Defined `printLinkedList` inside `main()` (not allowed in standard C)
- **Fix:** Move function definition outside `main()` to global scope
- **Lesson:** C doesn't support nested functions; always define functions at file scope

### ❌ Issue: Standards Compliance
- **Goal:** Write in **standard C** (C89/C99), not compiler extensions
- **Check:** No GCC-specific features

---

## Sample Input (record.txt)
```
Kelly 100
John 90
Tony 70
Jade 60
```

---

## Expected Behavior

1. **List stays sorted** in descending score order after insert/delete
2. **Duplicate names rejected** on insert
3. **new_record.txt matches current list** when program exits
4. **Memory properly freed** (no leaks)

---

## Testing Checklist

- [ ] `createList()` reads file and builds linked list correctly
- [ ] `printLinkedList()` displays all records in order
- [ ] `insertARecord()` maintains sorted order
- [ ] `insertARecord()` rejects duplicates
- [ ] `insertARecord()` handles head replacement (new highest score)
- [ ] `deleteARecord()` finds and removes by name
- [ ] `deleteARecord()` handles deleting head node
- [ ] `deleteARecord()` properly calls `free()`
- [ ] `saveLinkedList()` writes all records to file
- [ ] Full menu loop (i/d/q) works correctly

---

## Recommended Order of Implementation

1. ✅ **Understand:**  `createList()` + `printLinkedList()` (already done)
2. 🔲 **Implement:** `insertARecord()` (maintains sorted, rejects duplicates)
3. 🔲 **Implement:** `deleteARecord()` (find by name, handle head case, free)
4. 🔲 **Implement:** `saveLinkedList()` (traverse and write to file)
5. 🔲 **Test:** Full menu loop (i/d/q)

---

## Concepts Reinforced

- ✅ **Struct definition** and **typedef**
- ✅ **Pointers** and **dynamic memory** (malloc/free)
- ✅ **Linked list traversal** and **node insertion/deletion**
- ✅ **File I/O** (read/write)
- ✅ **String manipulation** (strcpy, strcmp)
- ✅ **Sorting logic** (maintaining order during insert)

---

## Progress Log

| Date | Task | Status | Notes |
|------|------|--------|-------|
| 3/30/2026 | Fix main() structure | ✅ | Removed nested function definition |
| 3/30/2026 | Understand createList | ✅ | Malloc, strcpy, file I/O all clear |
| 3/30/2026 | Understand printLinkedList | ✅ | Traversal pattern understood |
| TBD | Implement insertARecord | 🔲 | Need to fill 6 blanks |
| TBD | Implement deleteARecord | 🔲 | Need to fill 4 blanks + understand head case |
| TBD | Implement saveLinkedList | 🔲 | Need loop to write records |
| TBD | Full program test | 🔲 | Test menu and all operations |

---

## Tips for Debugging

1. **Use printf()** to trace values: `printf("pNode: %p, name: %s\n", pNode, pNode->name);`
2. **Test one function at a time** before integrating
3. **Check NULL pointers** before dereferencing
4. **Watch memory:** Print before/after malloc and free
5. **Verify file I/O:** Check if file opened correctly (`if (fp == NULL)`)

---

**Last Updated:** 3/30/2026  
**Status:** 40% complete (2 of 5 functions done)
