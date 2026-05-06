class Solution {

    public int sumOfTheDigitsOfHarshadNumber(int x) {

        int number = x;
        int sum = 0;

        while (number > 0) {

            int digit = number % 10;
            sum = sum + digit;

            number = number / 10;
        }

        if (x % sum == 0) {
            return sum;
        }

        return -1;
    }
}
