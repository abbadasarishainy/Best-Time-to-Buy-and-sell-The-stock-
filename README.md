# Best-Time-to-Buy-and-sell-The-stock
Best Time to Buy and sell The stock 
class Solution(object):
    def maxProfit(self, prices):
        min_price = float('inf')
        max_profit = 0
        for p in prices:
            if p < min_price:
                min_price = p
            elif p - min_price > max_profit:
                max_profit = p - min_price
        return max_profit