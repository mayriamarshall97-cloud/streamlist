import React, { useState, useEffect } from "react";
import "./StreamList.css";

function StreamList() {
  // State Variables
  const [input, setInput] = useState("");
  const [events, setEvents] = useState([]);
  const [editId, setEditId] = useState(null);
  const [isEditing, setIsEditing] = useState(false);
  const [filter, setFilter] = useState("all");

  // Load from localStorage (extra functionality)
  useEffect(() => {
    const savedEvents = localStorage.getItem("streamlist-events");
    if (savedEvents) {
      setEvents(JSON.parse(savedEvents));
    }
  }, []);

  // Save to localStorage
  useEffect(() => {
    localStorage.setItem("streamlist-events", JSON.stringify(events));
  }, [events]);

  // Add or Update Event
  const handleSubmit = (e) => {
    e.preventDefault();

    if (!input.trim()) return;

    if (isEditing) {
      setEvents(
        events.map((event) =>
          event.id === editId ? { ...event, text: input } : event
        )
      );
      setIsEditing(false);
      setEditId(null);
    } else {
      const newEvent = {
        id: Date.now(),
        text: input,
        completed: false,
      };
      setEvents([...events, newEvent]);
    }

    setInput(""); // Clear input after submit
  };

  // Edit Event
  const handleEdit = (id) => {
    const eventToEdit = events.find((event) => event.id === id);
    setInput(eventToEdit.text);
    setIsEditing(true);
    setEditId(id);
  };

  // Delete Event
  const handleDelete = (id) => {
    setEvents(events.filter((event) => event.id !== id));
  };

  // Complete Event
  const handleComplete = (id) => {
    setEvents(
      events.map((event) =>
        event.id === id
          ? { ...event, completed: !event.completed }
          : event
      )
    );
  };

  // Clear All Events
  const handleClearAll = () => {
    setEvents([]);
  };

  // Filter Events
  const filteredEvents = events.filter((event) => {
    if (filter === "completed") return event.completed;
    if (filter === "pending") return !event.completed;
    return true;
  });

  return (
    <div className="container">
      <h1>📺 StreamList</h1>

      {/* Form */}
      <form onSubmit={handleSubmit} className="form">
        <input
          type="text"
          placeholder="Enter your event..."
          value={input}
          onChange={(e) => setInput(e.target.value)}
        />

        <button type="submit">
          <span className="material-icons">
            {isEditing ? "update" : "add_circle"}
          </span>
        </button>
      </form>

      {/* Navigation Filters */}
      <div className="navigation">
        <button
          className={filter === "all" ? "active" : ""}
          onClick={() => setFilter("all")}
        >
          All
        </button>

        <button
          className={filter === "completed" ? "active" : ""}
          onClick={() => setFilter("completed")}
        >
          Completed
        </button>

        <button
          className={filter === "pending" ? "active" : ""}
          onClick={() => setFilter("pending")}
        >
          Pending
        </button>
      </div>

      {/* Event List */}
      <ul className="event-list">
        {filteredEvents.length === 0 ? (
          <p className="empty-message">No events found.</p>
        ) : (
          filteredEvents.map((event) => (
            <li
              key={event.id}
              className={event.completed ? "completed" : ""}
            >
              <span>{event.text}</span>

              <div className="actions">
                <span
                  className="material-icons complete"
                  onClick={() => handleComplete(event.id)}
                >
                  check_circle
                </span>

                <span
                  className="material-icons edit"
                  onClick={() => handleEdit(event.id)}
                >
                  edit
                </span>

                <span
                  className="material-icons delete"
                  onClick={() => handleDelete(event.id)}
                >
                  delete
                </span>
              </div>
            </li>
          ))
        )}
      </ul>

      {/* Footer Controls */}
      {events.length > 0 && (
        <div className="footer">
          <p>Total Events: {events.length}</p>
          <button onClick={handleClearAll}>
            <span className="material-icons">delete_forever</span>
            Clear All
          </button>
        </div>
      )}
    </div>
  );
}

export default StreamList;
