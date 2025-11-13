# voice-assistant
import speech_recognition as sr
import webbrowser
import datetime
import pyjokes
import sys
import os
import pyttsx3


def speechtx(text):
    try:
        engine = pyttsx3.init()
        voices = engine.getProperty("voices")
        engine.setProperty("voice", voices[0].id)
        rate = engine.getProperty("rate")
        engine.setProperty("rate", 150)
        engine.say(text)
        engine.runAndWait()
    except Exception as e:
        print(f"Text-to-speech error: {e}")


def sptext():
    """Voice recognition function using microphone"""
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        print("Listening...")
        recognizer.adjust_for_ambient_noise(source)
        audio = recognizer.listen(source)

    try:
        print("Recognizing...")
        command = recognizer.recognize_google(audio).lower()
        print(f"You said: {command}")
        return command
    except sr.UnknownValueError:
        print("Sorry, I didn't understand that.")
        return ""
    except sr.RequestError:
        print("Sorry, there was an error with the speech recognition service.")
        return ""


def sptext_no_microphone():
    print("Voice Assistant (Simulated Mode)")
    print("Commands: youtube, time, joke, search, weather, exit")
    print("-" * 40)
    user_input = input("Enter command: ").lower()
    return user_input


def process_command(command):
    if not command:
        return

    # Check for wake word first
    if "hey peter" in command or "peter" in command:
        command = command.replace("hey peter", "").replace("peter", "").strip()
        if not command:
            speechtx("Yes, how can I help you?")
            print("Peter: Yes, how can I help you?")
            return

    if "exit" in command or "quit" in command:
        speechtx("Goodbye!")
        print("Goodbye!")
        sys.exit()

    elif "youtube" in command:
        webbrowser.open("https://youtube.com")
        speechtx("Opening YouTube")
        print("Opening YouTube...")

    elif "time" in command:
        current_time = datetime.datetime.now().strftime("%I:%M %p")
        current_date = datetime.datetime.now().strftime("%B %d, %Y")
        time_message = f"Current time is {current_time}"
        speechtx(time_message)
        print(f"Current time: {current_time}")
        print(f"Today's date: {current_date}")

    elif "joke" in command:
        joke = pyjokes.get_joke()
        speechtx(joke)
        print(f"😂 {joke}")

    elif "search" in command:
        query = command.replace("search", "").strip()
        if query:
            webbrowser.open(f"https://www.google.com/search?q={query}")
            speechtx(f"Searching for {query}")
            print(f"🔍 Searching for: {query}")
        else:
            speechtx("What would you like me to search for?")
            print("What would you like me to search for?")

    elif "google" in command:
        query = command.replace("google", "").strip()
        if query:
            webbrowser.open(f"https://www.google.com/search?q={query}")
            speechtx(f"Googling {query}")
            print(f"🔍 Googling: {query}")
        else:
            webbrowser.open("https://www.google.com")
            speechtx("Opening Google")
            print("Opening Google...")

    elif "weather" in command:
        webbrowser.open("https://weather.com")
        speechtx("Opening weather dot com")
        print("Opening Weather.com...")

    elif "news" in command:
        webbrowser.open("https://news.google.com")
        speechtx("Opening Google News")
        print("Opening Google News...")

    elif "calculator" in command:
        os.system('calc')
        speechtx("Opening calculator")
        print("Opening Calculator...")

    elif "hello" in command or "hi" in command:
        speechtx("Hello! How can I help you today?")
        print("Hello! How can I help you today?")

    elif "how are you" in command:
        speechtx("I'm doing great! Ready to help you with tasks.")
        print("I'm doing great! Ready to help you with tasks.")

    else:
        error_msg = f"Sorry, I don't understand {command}"
        speechtx(error_msg)
        print(f"Sorry, I don't understand: '{command}'")
        print("Try: youtube, time, joke, search, weather, news, calculator")


def main():
    print("🎤 Voice Assistant 'Peter' Started!")
    print("Wake word: 'Hey Peter'")
    print("Mode: 1. Voice  2. Text")
    print("=" * 50)

    # Choose mode
    mode = input("Choose mode (1 for Voice, 2 for Text): ").strip()

    # Test text-to-speech
    speechtx("Voice assistant Peter started successfully!")

    while True:
        try:
            if mode == "1":
                # Voice mode
                command = sptext()
            else:
                # Text mode
                command = sptext_no_microphone()

            process_command(command)
            print("-" * 40)

        except KeyboardInterrupt:
            speechtx("Goodbye!")
            print("\nGoodbye!")
            break


if __name__ == "__main__":
    main()
