# Mini-Chatbot
A simple rule-based chatbot that runs in the terminal. It can chat about basic topics, tell jokes, do simple math, and remember your name during the conversation.
"""
Mini Chatbot
------------
A simple rule-based chatbot that runs in the terminal.
It can chat about basic topics, tell jokes, do simple math,
and remember your name during the conversation.

Run it with:
    python mini_chatbot.py
"""

import random
import re
from datetime import datetime

BOT_NAME = "Pixel"

GREETINGS = ["hi", "hello", "hey", "yo", "hiya", "sup"]
FAREWELLS = ["bye", "goodbye", "exit", "quit", "see ya", "later"]
THANKS = ["thanks", "thank you", "thx", "appreciate it"]

JOKES = [
    "Why do programmers prefer dark mode? Because light attracts bugs.",
    "I would tell you a UDP joke, but you might not get it.",
    "There are 10 types of people: those who understand binary and those who don't.",
    "Why did the developer go broke? Because he used up all his cache.",
    "I told my computer I needed a break, and it said no problem — it froze immediately.",
]

ABOUT_BOT = [
    "I'm {name}, a tiny chatbot made in Python!",
    "Just a friendly little script doing its best to chat with you.",
    "I live inside a Python file — no internet, no magic, just code.",
]


def get_time_response():
    now = datetime.now().strftime("%H:%M:%S")
    return f"Right now it's {now} on my system clock."


def try_math(text):
    """Detects and solves simple math expressions like '12 + 7' or 'what is 5*6'."""
    match = re.search(r"(-?\d+(?:\.\d+)?)\s*([+\-*/])\s*(-?\d+(?:\.\d+)?)", text)
    if not match:
        return None
    a, op, b = match.groups()
    a, b = float(a), float(b)
    try:
        if op == "+":
            result = a + b
        elif op == "-":
            result = a - b
        elif op == "*":
            result = a * b
        elif op == "/":
            result = a / b if b != 0 else None
            if result is None:
                return "Whoa, division by zero isn't something I can handle!"
        if result == int(result):
            result = int(result)
        return f"That equals {result}."
    except Exception:
        return None


def respond(text, user_name):
    lowered = text.lower().strip()

    if any(word in lowered for word in FAREWELLS):
        return f"Goodbye{', ' + user_name if user_name else ''}! Talk soon.", True

    if any(word in lowered for word in GREETINGS):
        return f"Hello{' ' + user_name if user_name else ''}! How can I help you today?", False

    if any(word in lowered for word in THANKS):
        return "You're very welcome!", False

    if "your name" in lowered:
        return f"My name is {BOT_NAME}.", False

    if "my name is" in lowered:
        name = lowered.split("my name is")[-1].strip().split()[0].capitalize()
        return f"Nice to meet you, {name}! I'll remember that.", False, name

    if "time" in lowered:
        return get_time_response(), False

    if "joke" in lowered:
        return random.choice(JOKES), False

    if "who are you" in lowered or "about you" in lowered:
        return random.choice(ABOUT_BOT).format(name=BOT_NAME), False

    math_answer = try_math(lowered)
    if math_answer:
        return math_answer, False

    if "how are you" in lowered:
        return "I'm just lines of code, but I'm running smoothly! How about you?", False

    fallback = [
        "Interesting! Tell me more.",
        "I'm not sure I understand, but I'm listening.",
        "Could you rephrase that for me?",
        "Hmm, I don't have a great answer for that one yet.",
    ]
    return random.choice(fallback), False


def main():
    print(f"=== {BOT_NAME} the Mini Chatbot ===")
    print("Type 'bye' or 'quit' anytime to end the chat.\n")

    user_name = ""
    print(f"{BOT_NAME}: Hi there! What's your name?")

    while True:
        user_input = input("You: ").strip()
        if not user_input:
            continue

        result = respond(user_input, user_name)

        if len(result) == 3:
            reply, should_exit, new_name = result
            user_name = new_name
        else:
            reply, should_exit = result

        print(f"{BOT_NAME}: {reply}")

        if should_exit:
            break


if __name__ == "__main__":
    main()