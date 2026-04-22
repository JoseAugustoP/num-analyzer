num = list()
c = 1
for c in range(1,6):
    n = int(input(f'Enter a number for Position {c}:'))
    num.append(n)
    c += 1
print(f'You entered the values {num}')
print(f'The highest value entered was {max(num)} in positions ', end=' ')
for n, v in enumerate(num):
    if v == max(num):
        print(f'{n + 1} \n', end='...')
print(f'The smallest value entered was {min(num)} in positions', end=' ')
for n, v in enumerate(num):
    if v == min(num):
        print(n + 1, end='...')
