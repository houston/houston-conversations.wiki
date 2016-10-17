It's simple to tie adapters for new Chat applications or SMS third-parties into Houston::Conversations, though. When you receive a message via the new service, pass it to `Houston::Conversations.hear`.

Here's a very simple client that would you let converse with Houston from the commandline:

```ruby
class TtyChannel
  def initialize(session)
    @session = session
  end

  def reply(message, *args)
    @session.say message
  end
end

class TtyMessage
  def initialize(session, text)
    @session = session
    @text = text
  end

  def to_s
    @text
  end

  def contexts
    [ :conversation, :tty ]
  end

  def channel
    TtyChannel.new(@session)
  end

  def sender
  end
end

class TtySession
  def listen!
    print prompt
    while text = gets
      message = TtyMessage.new(self, text)
      unless Houston::Conversations.hear(message)
        print prompt
      end
    end
  end

  def say(message)
    puts "houston >  #{message}"
    print prompt
  end

  def prompt
    "#{Etc.getlogin} >  "
  end
end

TtySession.new.listen!
```
