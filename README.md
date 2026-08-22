import customtkinter as ctk

from app.core.application import Application
from gui.main_window import MainWindow


ctk.set_appearance_mode("System")
ctk.set_default_color_theme("blue")


def main():

    application = Application()

    application.start()

    window = MainWindow(application)

    window.mainloop()

    application.stop()


if __name__ == "__main__":
    main()
