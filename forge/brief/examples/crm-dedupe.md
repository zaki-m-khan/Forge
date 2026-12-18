# Clean up duplicate CRM contacts

Our CRM has contacts from nine places. Event lists, enrichment exports, a LinkedIn export, an old CRM and a founder's personal sheet all got loaded into the same table, and now the same person shows up two or three times.

We want one record per real person. When two records get merged, the right one has to survive and the right values have to win, because owners, deals and email sequences hang off these records.

Some things must never happen. An open deal can't end up on the wrong person. Someone who unsubscribed can't become subscribed again because a merge picked the other copy. A shared inbox like sales@ is not one person. If it isn't clear what the right call is, ask a person instead of guessing.

Every change should be easy to see before it happens and easy to take back after.
