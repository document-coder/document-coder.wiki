# Project Owner Guide

## Adding and managing users.

To add users, visit your project homepage and click "User Management."
 - Users are represented by the email address they use to log in.
 - You can set permissions for users:
   - __annotate__: user can answer questions about a document.
   - __view schema__: user can see the questions (REQUIRED FOR ANNOTATORS)
   - __view content__: user can see the content of uploaded documents (REQUIRED FOR ANNOTATORS)
   - __view assignments__: user can see documents assigned on the "assignments" page.
   - __assign tasks__: user can assign or claim tasks and can mark them complete.
   - __manage content__: user can upload and delete documents
   - __modify schema__: user can edit the questions and options
   - __export data__: user can export all encodings and project content.
   - __review__: user can see the "review" page, showing annotators from _all_ coders on a single page.
   - __is_owner__: user can access or edit anything, including user management.

You cannot remove users, but removing all of a user's permissions will cause them to lose access to the project.

## Uploading documents.

Go to the "Upload & Manage Docs" page.

 - Click "add a new document source" to create a policy (e.g., "example.com privacy policy")
 - Click "add a new document collection" to create an collection of documents corresponding to an instance of that policy. (e.g., "example.com privacy policy on 2025-05-16")
 - Click "upload new document" to add a document to a given collection. You can add multiple documents to a single collection.
   - After uploading the document, you can edit any paragraphs that rendered oddly. DocumentCoder accepts most common markdown formatting queues.
   - Click "upload" after checking over the preview. The document is now added to the collection.
