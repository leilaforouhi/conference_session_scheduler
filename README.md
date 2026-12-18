import json
from pathlib import Path

DATA_FILE = Path("conference_data.json")


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, list):
            return [
                item for item in data
                if isinstance(item, dict)
            ]
        return []
    except (json.JSONDecodeError, OSError):
        print("Warning: Saved data could not be loaded.")
        return []


def save_data(sessions):
    DATA_FILE.write_text(
        json.dumps(sessions, indent=4),
        encoding="utf-8"
    )


def get_session_id(sessions):
    valid_ids = [
        session.get("id", 0)
        for session in sessions
        if isinstance(session.get("id"), int)
    ]
    return max(valid_ids, default=0) + 1


def add_session(sessions):
    title = input("Session title: ").strip()
    speaker = input("Speaker name: ").strip()
    room = input("Room name: ").strip()
    date = input("Date (YYYY-MM-DD): ").strip()
    start_time = input("Start time (HH:MM): ").strip()
    end_time = input("End time (HH:MM): ").strip()

    if not all([title, speaker, room, date, start_time, end_time]):
        print("All fields are required.")
        return

    try:
        from datetime import datetime

        datetime.strptime(date, "%Y-%m-%d")
        start = datetime.strptime(start_time, "%H:%M")
        end = datetime.strptime(end_time, "%H:%M")

        if end <= start:
            print("End time must be later than start time.")
            return

    except ValueError:
        print("Invalid date or time format.")
        return

    for session in sessions:
        if (
            session.get("date") == date
            and session.get("room", "").lower() == room.lower()
        ):
            existing_start = session.get("start_time", "")
            existing_end = session.get("end_time", "")

            if start_time < existing_end and end_time > existing_start:
                print("Room conflict: This room is already booked.")
                return

    session = {
        "id": get_session_id(sessions),
        "title": title,
        "speaker": speaker,
        "room": room,
        "date": date,
        "start_time": start_time,
        "end_time": end_time
    }

    sessions.append(session)
    save_data(sessions)
    print("Conference session added successfully.")


def list_sessions(sessions):
    if not sessions:
        print("No conference sessions scheduled.")
        return

    ordered = sorted(
        sessions,
        key=lambda item: (
            item.get("date", ""),
            item.get("start_time", "")
        )
    )

    print("\nCONFERENCE AGENDA")
    for session in ordered:
        print("-" * 45)
        print(f"ID: {session.get('id', 'N/A')}")
        print(f"Title: {session.get('title', 'N/A')}")
        print(f"Speaker: {session.get('speaker', 'N/A')}")
        print(f"Room: {session.get('room', 'N/A')}")
        print(f"Date: {session.get('date', 'N/A')}")
        print(
            f"Time: {session.get('start_time', 'N/A')} - "
            f"{session.get('end_time', 'N/A')}"
        )


def search_sessions(sessions):
    keyword = input("Enter a title or speaker keyword: ").strip().lower()

    if not keyword:
        print("Search keyword cannot be empty.")
        return

    results = [
        session for session in sessions
        if keyword in session.get("title", "").lower()
        or keyword in session.get("speaker", "").lower()
    ]

    if not results:
        print("No matching sessions found.")
        return

    print("\nSEARCH RESULTS")
    for session in results:
        print(
            f"ID: {session.get('id')} | "
            f"{session.get('title')} | "
            f"Speaker: {session.get('speaker')} | "
            f"Date: {session.get('date')}"
        )


def delete_session(sessions):
    try:
        session_id = int(input("Enter session ID to delete: "))
    except ValueError:
        print("Please enter a valid numeric ID.")
        return

    updated = [
        session for session in sessions
        if session.get("id") != session_id
    ]

    if len(updated) == len(sessions):
        print("Session not found.")
        return

    sessions[:] = updated
    save_data(sessions)
    print("Session deleted successfully.")


def main():
    sessions = load_data()

    while True:
        print("\nCONFERENCE SESSION SCHEDULER")
        print("1. Add session")
        print("2. View conference agenda")
        print("3. Search sessions")
        print("4. Delete session")
        print("5. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_session(sessions)
        elif choice == "2":
            list_sessions(sessions)
        elif choice == "3":
            search_sessions(sessions)
        elif choice == "4":
            delete_session(sessions)
        elif choice == "5":
            print("Conference scheduler closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
