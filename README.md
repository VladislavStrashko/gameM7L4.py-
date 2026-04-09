# gameM7L4.py-

import random
import speech_recognition as sr


words = {
    "яблоко": "apple",
    "дом": "house",
    "книга": "book",
    "кошка": "cat",
    "собака": "dog",
    "стол": "table",
    "окно": "window",
    "чашка": "cup",
    "ручка": "pen",
    "машина": "car"
}


points = 10
time_limit = 15


def get_random_word():
    russian_word = random.choice(list(words.keys()))
    return russian_word, words[russian_word]

def listen(timeout):
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        print("Говорите перевод на английском (У вас есть {} секунд)".format(timeout))
        recognizer.adjust_for_ambient_noise(source)
        
        try:
            audio = recognizer.listen(source, timeout=timeout)
            recognized_text = recognizer.recognize_google(audio, language="en-US").lower()
            print("Вы сказали:", recognized_text)
            return recognized_text
        except sr.WaitTimeoutError:
            print("Время вышло!")
            return ""
        except sr.UnknownValueError:
            print("Не удалось распознать речь.")
            return ""
        except sr.RequestError:
            print("Ошибка распознавания.")
            return ""

def play_game():
    
    print("Привет")
    print("Добро пожаловать в игру по изучению английского языка")
    
    total_score = 0
    total_rounds = 5 

    for i in range(total_rounds):
        russian, english = get_random_word()
        print("Слово: {}".format(russian))
        
        answer = listen(time_limit)
        
        if answer == english:
            print("Правильно! Вы получаете {} очков.".format(points))
            total_score += points
        elif answer == "":
            print("Пропущено.")
        else:
            print("Неправильно. Правильный ответ: {}".format(english))

    print("Игра окончена")
    print("Ваш итоговый результат: {} очков".format(total_score))



if __name__ == "__main__":
    play_game()
