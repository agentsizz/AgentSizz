 # Privacy Policy for AgentSizz
  
    **Effective Date:** December 2, 2026  
    **Contact:** ak.alexkim@gmail.com
  
    AgentSizz is a private automation bot for an invite-only Signal group chat. It is not offered to the general public.
  
    ## Information We Access and How We Use It
  
    1. **Signal Messages**
       - AgentSizz only processes Signal messages from authorized group numbers when explicitly tagged with `@agentsizz` (along with any message directly quoted in that tag).
       - It does not passively monitor, profile, or store ongoing group chat conversations.
       - Temporary event drafts created during an `@agentsizz` scheduling flow are held in memory only and automatically expire after 30 minutes (or immediately upon confirmation or cancellation).
  
    2. **Google Calendar Access**
       - With the authorizing user's consent via Google OAuth (`calendar.events` and `calendar.readonly`), AgentSizz creates events solely on the designated `JerseyBoys` Google Calendar and sends event          
       invitations to `jerseyajushis@googlegroups.com` and the configured group member email list.
       - Events are created only after an authorized group member explicitly replies `@agentsizz confirm`.
       - AgentSizz does not use Google Calendar data for advertising, profiling, or resale.
  
    3. **Third-Party Processing**
       - Text explicitly sent to `@agentsizz` is transmitted to the Google Gemini API solely to perform the requested fact-check or extract event details (title, date, time, location, and notes).
  
    ## Data Storage, Security, and Retention
    - OAuth tokens and the group invite email list are stored locally on a private server with restricted file permissions (`0600`) and are never shared with third parties.
    - Standard service logs record minimal operational events and errors for troubleshooting.
  
    ## Google API Services User Data Policy
    AgentSizz's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the  
    Limited Use requirements.
  
    ## Revoking Access & Deletion Requests
    You can revoke AgentSizz's Google Calendar access at any time from your Google Account permissions page (`https://myaccount.google.com/permissions`). To request removal of stored tokens or your email from   
    the invite list, contact **ak.alexkim@gmail.com**.
