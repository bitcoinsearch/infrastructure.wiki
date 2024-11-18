This is a sequence diagram of all the components in the bitcoin search ecosystem.

Notes:
- [[scraperV2]] which will eventually replace the original scraping operations is not included in this diagram

```mermaid
sequenceDiagram
    participant User
    participant Chat as chat-btc
    participant ChatDB as SupaBase
    participant ChatServer as chat-btc Server
    participant LN as LN node
    participant Search as bitcoin-search
    participant ESProxy as Elasticsearch-proxy
    
    participant ES as Elasticsearch
    participant Scraper 
    participant S as Summarizer
    participant OpenAI
    participant G as GitHub
    participant TLDR

    note over Scraper, ES: Scrape bitcoin-dev mailing list
    loop daily at 00:00 AM UTC
        Scraper->>Scraper: Scrape bitcoin-dev list <br> generate thread dumps
        Scraper->>Scraper: Parse dumps to create <br> a document per message
        Scraper->>ES: Add documents for new messages 
    end
    note over Scraper, ES: Scrape delving-bitcoin [missing]
    note over Scraper, ES: Scrape bitcoin.stackexchange.com
    loop every Sunday at 00:00 AM UTC
        alt directory not exist
            Scraper->>Scraper: download data from archive
        end
        Scraper->>Scraper: Parse the XML files for Users and Posts
        loop for each Post
            alt Post is a Question
                Scraper->>Scraper: Prepare document of type `question`
            else Post is an Answer
                Scraper->>Scraper: Prepare document of type `answer`
            end
            Scraper->>ES: Check existence, add document if new 
        end
    end
    note over Scraper, ES: Scrape Bitcoin Optech [missing]
    note over Scraper, ES: Scrape BitcoinTalk [missing]
    note over Scraper, ES: Scrape Bitcoin Transcripts
    loop every Wednesday at 01:00 PM UTC
        alt repo not exist
            Scraper-->GitHub: download bitcointranscripts repo
        end
        loop for each markdown file, ignoring translations
            Scraper->>Scraper: Parse to create a document per transcript
            Scraper->>ES: Check existence, add document if new 
        end
    end

    note over ES, G: Summarize bitcoin-dev, lightning-dev, delvingbitcoin
    loop daily at 01:00 AM UTC - XML Generation Script
        loop for each source
            S->>+ES: Query ES index for last 30-days
            ES-->>-S: Return relevant documents
            S->>S: Retrieve all existing XML files (summaries) for the given source
            loop for each thread
                loop for each new post without XML file (summary)
                    S->>+OpenAI: Prompt for summary
                    OpenAI-->>-S: Return generated summary
                    S->>S: Generate XML file with summary
                end
                S->>S: Compile input for summary generation using <br> - the individual summaries of previous posts <br> - the actual content of newer posts
                S->>+OpenAI: Prompt for summary of the thread
                OpenAI-->>-S: Return generated summary
                S->>S: Generate `combined_summary` XML file <br>
            end
        end
        S->>+G: Commit XML files
    end

    note over ES, S: Add Summaries to Elasticsearch Index
    loop daily at 02:00 AM UTC - Push Summary From XML Files to ES INDEX
        S->>+ES: Query for documents without summary
        ES-->>-S: Return relevant documents
        loop for each document
            S->>S: Extract summary from relevant XML file
            S->>ES: Update document with summary
        end
    end

    note over ES, S: Add Combined Summaries to Elasticsearch Index
    loop daily at 02:30 AM UTC - Push Combined Summary From XML Files to ES INDEX
        S->>S: Process all 'combined_summary' XML files to <br> transform them into documents
        loop for each 'combined_summary' document
            S->>ES: Check existence, insert or update accordingly
        end
        
    end
    
    note over ES, G: Generate homepage for TLDR
    loop daily at 03:00 AM UTC - Python Homepage Update Script 
        loop for each source
            S->>+ES: Query for last 7-days
            S->>S: Compile 'Active Threads' List <br> (based on number of replies, <br> max 3)
            S->>S: Compile 'Recent Threads' List
            S->>S: Compile 'Today in History' List
        end
        note over S, OpenAI: Generate header summary
        alt Recent Threads exist
            S->>+OpenAI: Prompt for Recent Threads summary
            OpenAI-->>-S: Return generated summary
        else no Recent Threads
            S->>+OpenAI: Prompt for Active Threads summary
            OpenAI-->>-S: Return generated summary
        end
        S->>S: Generate JSON file for Homepage
        S->>+G: Commit homepage.json file
    end

    note over ES, G: Generate Weekly Newsletter
    loop every Monday at 03:30 AM UTC - Python Newsletter Generation Script
        loop for each source
            S->>+ES: Query ES index for last 7-days
            S->>S: Compile 'New Threads' List
            S->>S: Compile 'Active Threads' List
        end
        note over S, OpenAI: Generate header summary
        alt New Threads exist
            S->>+OpenAI: Prompt for New Threads summary
            OpenAI-->>-S: Return generated summary
        else no New Threads
            S->>+OpenAI: Prompt for Active Threads summary
            OpenAI-->>-S: Return generated summary
        end
        S->>S: Generate JSON file for Newsletter
        S->>+G: Commit newsletter.json file
    end

    note over G, TLDR: Update TLDR's submodule
    loop daily at 04:00 AM UTC - Update Submodules
        TLDR-->G: Fetch submodule from Summarizer
        TLDR->>G: Commit updated submodules
    end

    note over TLDR: Send Newsletter
    loop every Monday at 12:00 PM UTC - Send Newsletter
        TLDR->>TLDR: Generate HTML content from newsletter.json
        TLDR->>TLDR: Send Newsletter using Mailchimp
    end

    note over User, ES: Search Engine
    
    
    loop Each User Query
        User->>+Search: Submit search query
        note right of Search: Supports <br/> - Query text <br/> - Filters (authors, domain)
        Search->>Search: Update URL with query parameters
        note over Search: URL update triggers new search
        Search->>+ESProxy: Send search request
        ESProxy->>ESProxy: Construct Elasticsearch query
        ESProxy->>+ES: Send query
        ES-->>-ESProxy: Return search results
        ESProxy-->>-Search: Return search results
        Search-->>-User: Display formatted results
    end

    note over User,OpenAI: Chat Interface
    User->>Chat: Select author
    Chat->>Chat: Update URL with `author=X` parameter
    note over Chat: Redirect to author's page
    User->>Chat: Submit input for author
    Chat->>Chat: Add user's message to chat history
    Chat->>+ChatDB: Request cached answers <br/> for the given `question` and `author`
    ChatDB-->>-Chat: Return result
    alt Cached answer exist
        Chat->>User: Stream Answer
    else no Cached answer
        Chat->>+ChatServer: Request answer
        note right of ChatServer: Includes <br/> - Query text (user's question) <br/> - author's name <br> - Last 6 messages of chat history
        note over User, LN: L402 Payment Flow
        alt rate limiting: >5 requests from the same IP in 30 minutes
            ChatServer->>LN: Generate Invoice <br> (`DEFAULT_PAYMENT_PRICE`)
            ChatServer->>Chat: Return 402 status
            Chat->>User: Display Payment Options
            User->>Chat: Select Payment Option
            Chat->>+ChatServer: L402 Request (includes selected payment option)
            ChatServer->>LN: Generate Invoice <br> (based on payment option)
        end
        ChatServer->>+OpenAI: Prompt to extract keywords from user's last 10 questions <br/> (gpt-3.5-turbo)
        OpenAI-->>-ChatServer: Return keywords
        ChatServer->>ChatServer: Extract keywords from user's latest question <br/> (keyword-extractor)
        note over ChatServer: Determine the keywords to search <br/> by using the first available set of keywords <br/> or the query as a fallback
        ChatServer->>+ES: Search using keyword
        ES-->>-ChatServer: Return search results
        alt no Search results
            ChatServer->>+ES: Search using original question
            ES-->>-ChatServer: Return search results
        end
        alt no Search results
            ChatServer-->>Chat: Return 'Not able to find an answer' message
            Chat-->>User: Stream message
        else Search results exist
        note over ChatServer: Process Search Results
        ChatServer->>ChatServer: Filter out StackExchange questions 
        note over ChatServer: Build chat messages for GPT
            loop until token length under the `TOKEN_UPPER_LIMIT`
                ChatServer->>ChatServer: Generate context block from search results
                ChatServer->>ChatServer: Build system message for GPT using <br> the context block and <br> prepend it to chat history
                alt over the `TOKEN_UPPER_LIMIT`
                    ChatServer->>ChatServer: remove the last search result
                end
                alt chat history includes more than 4 messages 
                    ChatServer->>ChatServer: remove the last message
                end
            end
            ChatServer->>OpenAI: Prompt using the chat messages <br> (/v1/chat/completions)
            OpenAI-->>ChatServer: Stream Answer
            ChatServer-->>-Chat: Stream Answer
            Chat-->>User: Stream Answer
        end
    end
```