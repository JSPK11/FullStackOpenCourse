sequenceDiagram
    participant Browser
    participant Server

    Browser->>Server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa (content + date)
    activate Server
    Server-->>Browser: HTML document
    deactivate Server

    Note Browser: the browser add the note into a notes array, execute redrawNotes and then send to server
