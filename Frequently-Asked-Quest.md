import random
import asyncio
import sympy as sp
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes, MessageHandler, filters, ConversationHandler, CallbackQueryHandler

TOKEN = '7525589245:AAFMDjWjrdzePwEu-4gyb02vslWW9HCKUTg'

IQ_QUESTION, GUESS_NUMBER, TICTACTOE, RPS, MATH_SOLVE = range(5)

iq_questions = {
    1: "What number comes next in the sequence: 2, 6, 12, 20, 30, 42, ?",
    2: "If some cats are tigers, and all tigers are wild animals, can we conclude that some cats are wild animals?",
    3: "What is the next number in the sequence: 1, 1, 2, 6, 24, 120, ?",
    4: "If a train travels 60 miles in 1 hour, how far will it travel in 3 hours?",
    5: "What is the missing letter in this series: A, C, F, J, O, ?",
    6: "Which number is missing: 3, 9, 27, ?, 243",
    7: "If you rearrange the letters 'CIFAIPC' you would have the name of a(n):",
    8: "A man is four times as old as his son. In 20 years, he will be twice as old as his son. How old is the son now?",
    9: "What comes next in the sequence: 16, 25, 36, 49, ?",
    10: "If a clock shows 3:15, what is the angle between the hour and the minute hand?",
    11: "What is the next letter in the series: B, D, G, K, ?",
    12: "If the sum of three consecutive odd numbers is 81, what is the middle number?",
    13: "What comes next in the pattern: 8, 4, 2, 1, 0.5, ?",
    14: "If the day after tomorrow is Thursday, what day was yesterday?",
    15: "Solve for x: 5x - 7 = 3x + 9",
    16: "What is the next term in the sequence: 5, 10, 20, 40, ?",
    17: "Find the odd one out: 125, 216, 343, 512, 729",
    18: "If a triangle has angles of 30° and 60°, what is the third angle?",
    19: "What comes next in the series: 1, 4, 9, 16, 25, ?",
    20: "In a certain code, DOG = 4157 and CAT = 3126. What does BAT equal?",
    21: "Which word is the odd one out: Apple, Banana, Orange, Carrot?",
    22: "What is the missing number: 2, 4, 8, 16, 32, ?",
    23: "What comes next in the series: 2, 5, 9, 14, ?",
    24: "A rectangle has a length of 12 units and a width of 5 units. What is the area?",
    25: "If 7x + 4 = 25, what is x?",
    26: "What comes next in the sequence: 3, 7, 12, 18, ?",
    27: "Which number is missing: 1, 2, 6, 24, ?",
    28: "If a man’s age is 36 years, and his son is 12, how many years ago was he three times as old as his son?",
    29: "What is the next letter in the series: A, E, I, M, ?",
    30: "Which is heavier: a pound of feathers or a pound of bricks?",
    31: "What comes next in the series: 1, 3, 7, 15, ?",
    32: "Which number is missing: 64, 32, 16, 8, ?",
    33: "If Sally is 4 years older than John, and John is 3 years older than Peter, who is 10, how old is Sally?",
    34: "What is the next term in the sequence: 3, 9, 27, 81, ?",
    35: "What is the missing number: 10, 9, 7, 4, ?",
    36: "If you rearrange the letters 'MALECR' you get the name of a:",
    37: "What is the next letter in the series: D, G, J, M, ?",
    38: "Which is the odd one out: 2, 3, 5, 7, 9, 11",
    39: "If two pencils cost 12 cents, how much do 12 pencils cost?",
    40: "What is the missing number: 1, 3, 6, 10, 15, ?",
    41: "What is the next term in the sequence: 100, 98, 94, 88, ?",
    42: "If a triangle has angles of 40° and 50°, what is the third angle?",
    43: "Solve for x: 4x + 5 = 29",
    44: "What comes next in the series: 1, 4, 8, 13, ?",
    45: "Which number is the missing one: 6, 11, 17, 24, ?",
    46: "What is the next letter in the series: H, K, N, Q, ?",
    47: "If a car travels 90 miles in 1.5 hours, what is its average speed?",
    48: "What is the next number in the sequence: 2, 7, 14, 23, ?",
    49: "Which word is the odd one out: Pen, Pencil, Eraser, Notebook?",
    50: "What comes next in the series: 2, 5, 10, 17, 26, ?",
    51: "A rectangle has a length of 8 units and a width of 6 units. What is the perimeter?",
    52: "What is the missing number: 5, 10, 20, 40, ?",
    53: "Which number is the odd one out: 64, 81, 100, 121, 144?",
    54: "What comes next in the series: 3, 9, 18, 30, ?",
    55: "What is the next term in the sequence: 1, 4, 9, 16, 25, ?",
    56: "What number comes next in the sequence: 10, 20, 35, 55, 80, ?",
    57: "Which word is the odd one out: Cat, Dog, Hamster, Elephant?",
    58: "Solve for x: 6x - 8 = 16",
    59: "What is the next number in the sequence: 4, 12, 36, 108, ?",
    60: "If a triangle has sides of 3, 4, and 5 units, what kind of triangle is it?",
    61: "What comes next in the series: 1, 1, 2, 3, 5, 8, ?",
    62: "What is the next letter in the series: F, G, I, L, ?",
    63: "If 3x + 5 = 20, what is x?",
    64: "What comes next in the series: 6, 11, 17, 24, ?",
    65: "If a rectangle has a length of 15 units and a width of 10 units, what is the area?",
    66: "Which number is missing: 3, 5, 8, 12, ?",
    67: "What is the next number in the sequence: 5, 10, 15, 20, ?",
    68: "If a man is twice as old as his sister, and the sum of their ages is 36, how old is the man?",
    69: "What comes next in the series: 1, 3, 6, 10, 15, ?",
    70: "What is the next letter in the series: M, N, O, P, ?",
    71: "Which number is the odd one out: 2, 4, 6, 8, 9, 10?",
    72: "What number comes next in the sequence: 3, 6, 12, 24, ?",
    73: "What is the next term in the sequence: 10, 20, 30, 50, ?",
    74: "Solve for x: 4x + 2 = 18",
    75: "What is the next letter in the series: A, C, F, J, O, ?",
    76: "Which number is missing: 100, 90, 72, 46, ?",
    77: "If a triangle has angles of 45°, 45°, and 90°, what type of triangle is it?",
    78: "What is the next term in the sequence: 2, 5, 11, 23, ?",
    79: "If you rearrange the letters 'LEPAHNT' you get the name of a(n):",
    80: "What comes next in the series: 1, 8, 27, 64, ?",
    81: "Solve for x: 7x - 3 = 25",
    82: "What is the next letter in the series: W, X, Y, Z, ?",
    83: "Which number is missing: 0, 1, 1, 2, 3, ?",
    84: "What number comes next in the sequence: 4, 8, 16, 32, ?",
    85: "If a man is 3 times as old as his daughter, and the sum of their ages is 48, how old is the daughter?",
    86: "What is the next letter in the series: Q, S, U, W, ?",
    87: "What number comes next in the sequence: 9, 18, 36, 72, ?",
    88: "Which word is the odd one out: Cat, Dog, Bird, Fish?",
    89: "What comes next in the series: 5, 25, 125, 625, ?",
    90: "What is the next letter in the series: B, E, H, K, ?",
    91: "What is the missing number: 1, 4, 9, 16, ?",
    92: "If 4x + 12 = 28, what is x?",
    93: "What is the next term in the sequence: 50, 45, 40, 35, ?",
    94: "Which number is missing: 2, 6, 12, 20, ?",
    95: "What is the next letter in the series: P, Q, R, S, ?",
    96: "Solve for x: 3x + 12 = 21",
    97: "What is the next term in the sequence: 4, 9, 16, 25, ?",
    98: "A man is 3 times as old as his son. In 15 years, he will be twice as old as his son. How old is his son?",
    99: "What is the next letter in the series: D, G, K, N, ?",
    100: "What comes next in the series: 3, 5, 7, 11, ?",
    101: "If a train travels 60 miles in 1 hour, how far will it travel in 3 hours?",
    102: "What comes next in the series: 1, 3, 6, 10, 15, ?",
    103: "What is the next letter in the series: Z, Y, X, W, ?",
    # Add all the way to 150
}

iq_answers = {
    1: "56",
    2: "Yes",
    3: "720",
    4: "180 miles",
    5: "U",
    6: "81",
    7: "Pacific",
    8: "10 years",
    9: "64",
    10: "7.5 degrees",
    11: "P",
    12: "27",
    13: "0.25",
    14: "Monday",
    15: "x = 8",
    16: "80",
    17: "216",
    18: "90°",
    19: "36",
    20: "2126",
    21: "Carrot",
    22: "64",
    23: "20",
    24: "60 square units",
    25: "x = 3",
    26: "25",
    27: "120",
    28: "6 years ago",
    29: "Q",
    30: "They weigh the same",
    31: "31",
    32: "4",
    33: "17",
    34: "243",
    35: "0",
    36: "Camel",
    37: "P",
    38: "9",
    39: "72 cents",
    40: "21",
    41: "80",
    42: "90°",
    43: "x = 6",
    44: "19",
    45: "32",
    46: "T",
    47: "60 miles per hour",
    48: "34",
    49: "Eraser",
    50: "37",
    51: "28 units",
    52: "80",
    53: "81",
    54: "45",
    55: "36",
    56: "110",
    57: "Elephant",
    58: "x = 4",
    59: "324",
    60: "Right-angled triangle",
    61: "13",
    62: "P",
    63: "x = 5",
    64: "32",
    65: "150 square units",
    66: "17",
    67: "25",
    68: "24 years",
    69: "21",
    70: "Q",
    71: "9",
    72: "48",
    73: "80",
    74: "x = 4",
    75: "U",
    76: "12",
    77: "Isosceles right triangle",
    78: "47",
    79: "Elephant",
    80: "125",
    81: "x = 4",
    82: "None",
    83: "5",
    84: "64",
    85: "12 years",
    86: "Y",
    87: "144",
    88: "Fish",
    89: "3125",
    90: "N",
    91: "25",
    92: "x = 4",
    93: "30",
    94: "30",
    95: "T",
    96: "x = 3",
    97: "36",
    98: "15 years",
    99: "Q",
    100: "13",
    101: "180 miles",
    102: "21",
    103: "V",
    # Add corresponding answers up to 150
}

async def iq_test_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_data = context.user_data
    user_data["iq_level"] = 1
    question = iq_questions.get(user_data["iq_level"])
    await update.message.reply_text(f"Level 1: {question}")
    return IQ_QUESTION

async def iq_test_question(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_data = context.user_data
    current_level = user_data.get("iq_level", 1)
    user_answer = update.message.text.strip().lower()
    correct_answer = iq_answers.get(current_level).strip().lower()
    if user_answer == correct_answer:
        await update.message.reply_text(f"Correct! 🎉 Moving to level {current_level + 1}.")
        user_data["iq_level"] += 1
        if user_data["iq_level"] > len(iq_questions):
            await update.message.reply_text("Congratulations! You've completed all levels!")
            return ConversationHandler.END
        else:
            next_question = iq_questions.get(user_data["iq_level"])
            await update.message.reply_text(f"Level {user_data['iq_level']}: {next_question}")
            return IQ_QUESTION
    else:
        await update.message.reply_text(f"Wrong answer! The correct answer was '{correct_answer}'. Returning to level 1.")
        user_data["iq_level"] = 1
        first_question = iq_questions.get(user_data["iq_level"])
        await update.message.reply_text(f"Level 1: {first_question}")
        return IQ_QUESTION

async def thanos_snap(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Thanos is snapping in 3 seconds...")
    await asyncio.sleep(3)
    messages = await context.bot.get_chat_history(update.message.chat_id)
    for message in messages:
        try:
            await context.bot.delete_message(update.message.chat_id, message.message_id)
        except:
            pass

async def guess_number_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_data = context.user_data
    user_data["secret_number"] = random.randint(1, 100)
    await update.message.reply_text("I've thought of a number between 1 and 100. Try to guess it!")
    return GUESS_NUMBER

async def guess_number(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_data = context.user_data
    secret_number = user_data.get("secret_number")
    try:
        guess = int(update.message.text)
        if guess == secret_number:
            await update.message.reply_text("Congratulations! You guessed the number correctly! 🎉")
            return ConversationHandler.END
        elif guess < secret_number:
            await update.message.reply_text("Too low! Try again.")
        else:
            await update.message.reply_text("Too high! Try again.")
        return GUESS_NUMBER
    except ValueError:
        await update.message.reply_text("Please enter a valid number.")
        return GUESS_NUMBER

async def math_solver_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Please send me a math expression to solve. Example: 2x + 5 = 15")
    return MATH_SOLVE

async def math_solver(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        expression = update.message.text
        symbol = sp.symbols('x')
        equation = sp.Eq(eval(expression.replace("=", "==")), 0)
        solution = sp.solve(equation, symbol)
        await update.message.reply_text(f"The solution is: {solution}")
    except Exception as e:
        await update.message.reply_text(f"Error solving equation: {e}")
    return MATH_SOLVE

async def rock_paper_scissors_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("Rock", callback_data='rock')],
        [InlineKeyboardButton("Paper", callback_data='paper')],
        [InlineKeyboardButton("Scissors", callback_data='scissors')],
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text("Choose Rock, Paper, or Scissors:", reply_markup=reply_markup)
    return RPS

async def rock_paper_scissors(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_choice = update.callback_query.data
    bot_choice = random.choice(['rock', 'paper', 'scissors'])
    await update.callback_query.answer()
    result = ""
    if user_choice == bot_choice:
        result = "It's a tie!"
    elif (user_choice == 'rock' and bot_choice == 'scissors') or \
         (user_choice == 'paper' and bot_choice == 'rock') or \
         (user_choice == 'scissors' and bot_choice == 'paper'):
        result = f"You win! Bot chose {bot_choice}."
    else:
        result = f"You lose! Bot chose {bot_choice}."
    await update.callback_query.edit_message_text(result)
    return RPS

async def tic_tac_toe_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_data = context.user_data
    user_data["board"] = [["-" for _ in range(3)] for _ in range(3)]
    user_data["turn"] = "X"
    await update.message.reply_text("Tic Tac Toe! You are 'X'. Make a move by typing row,column (e.g., 1,1 for top-left).")
    return TICTACTOE

async def tic_tac_toe(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_data = context.user_data
    board = user_data.get("board", [["-" for _ in range(3)] for _ in range(3)])
    move = update.message.text.strip()
    try:
        row, col = map(int, move.split(","))
        if board[row - 1][col - 1] != "-":
            await update.message.reply_text("Invalid move! Spot already taken.")
            return TICTACTOE
        board[row - 1][col - 1] = user_data["turn"]
        display_board = "\n".join(" ".join(row) for row in board)
        await update.message.reply_text(f"Current board:\n{display_board}")
        if check_winner(board):
            await update.message.reply_text(f"{user_data['turn']} wins! 🎉")
            return ConversationHandler.END
        elif is_draw(board):
            await update.message.reply_text("It's a draw!")
            return ConversationHandler.END
        user_data["turn"] = "O" if user_data["turn"] == "X" else "X"
        return TICTACTOE
    except (ValueError, IndexError):
        await update.message.reply_text("Invalid input! Please enter row,column (e.g., 1,1 for top-left).")
        return TICTACTOE

def check_winner(board):
    for row in board:
        if row[0] == row[1] == row[2] != "-":
            return True
    for col in range(3):
        if board[0][col] == board[1][col] == board[2][col] != "-":
            return True
    if board[0][0] == board[1][1] == board[2][2] != "-" or board[0][2] == board[1][1] == board[2][0] != "-":
        return True
    return False

def is_draw(board):
    return all(cell != "-" for row in board for cell in row)

async def crazy_mode(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Crazy mode activated! Text will disappear in 2 seconds...")
    await asyncio.sleep(2)
    await context.bot.delete_message(update.message.chat_id, update.message.message_id)

async def greeting(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Hi Sir, welcome to hacking world, how can I help you?\n\n**Available Commands:**\n/start - Start the Bot\n/help - Help with the commands\n/games - See a list of games\n/play - Start a game\n/iqtest - Start IQ Test\n/guessnumber - Guess a number game\n/mathsolver - Solve a math equation\n/rps - Rock Paper Scissors\n/tictactoe - Play Tic Tac Toe\n/crazymode - Activate Crazy Mode (disappears text)\n/snap - Thanos Snap (deletes all messages)")

def main():
    application = ApplicationBuilder().token(TOKEN).build()

    conv_handler = ConversationHandler(
        entry_points=[
            CommandHandler('start', greeting),
            CommandHandler('iqtest', iq_test_start),
            CommandHandler('guessnumber', guess_number_start),
            CommandHandler('mathsolver', math_solver_start),
            CommandHandler('rps', rock_paper_scissors_start),
            CommandHandler('tictactoe', tic_tac_toe_start),
            CommandHandler('crazymode', crazy_mode),
            CommandHandler('snap', thanos_snap)
        ],
        states={
            IQ_QUESTION: [MessageHandler(filters.TEXT & ~filters.COMMAND, iq_test_question)],
            GUESS_NUMBER: [MessageHandler(filters.TEXT & ~filters.COMMAND, guess_number)],
            TICTACTOE: [MessageHandler(filters.TEXT & ~filters.COMMAND, tic_tac_toe)],
            RPS: [CallbackQueryHandler(rock_paper_scissors)],
            MATH_SOLVE: [MessageHandler(filters.TEXT & ~filters.COMMAND, math_solver)],
        },
        fallbacks=[CommandHandler('start', greeting)],
        per_message=True
    )

    application.add_handler(conv_handler)

    application.run_polling()

if __name__ == '__main__':
    main()