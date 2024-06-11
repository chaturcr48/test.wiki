class Solution:
    def __init__(self):
        self.memo = None
        self.max_len = 0

    def lcs_recursive(self, S1, S2, i, j, count):
        if i == 0 or j == 0:
            return count

        if self.memo[i][j] is not None:
            return self.memo[i][j]

        if S1[i - 1] == S2[j - 1]:
            count = self.lcs_recursive(S1, S2, i - 1, j - 1, count + 1)
            self.memo[i][j] = count
            self.max_len = max(self.max_len, count)
        else:
            self.lcs_recursive(S1, S2, i - 1, j, 0)
            self.lcs_recursive(S1, S2, i, j - 1, 0)
            self.memo[i][j] = count

        return count

    def longestCommonSubstr(self, S1, S2, m, n):
        self.memo = [[None] * (n + 1) for _ in range(m + 1)]
        self.lcs_recursive(S1, S2, m, n, 0)
        return self.max_len

# Testing the solution
S1 = "ABCDGH"
S2 = "ACDGHR"
m = len(S1)
n = len(S2)

solution = Solution()
print(solution.longestCommonSubstr(S1, S2, m, n))  # Expected output: 4 ("CDGH")
