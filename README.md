# Find-he-index-of-the-first-occurence-in-a-string
class Solution(object):     def strStr(self, haystack, needle):         return haystack.find(needle)         n, m = len(haystack), len(needle)         if m == 0:             return 0  # Empty needle          for i in range(n - m + 1):             if haystack[i:i + m] == needle:                 return i         return -1
