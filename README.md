# Enhance LangGraph Agent with Memory and Tool Confirmation

## Requirements
- [high] Install Rich: Add the Rich library for pretty console output: `pip install rich`. Use `Console` for printing.
- [high] Add Memory Support: Instantiate `MemorySaver` and pass it as `checkpointer` to `create_agent`. Use a `thread_id` in the config to maintain conversation context.
- [high] Configure Interrupt Before Tools: Set `interrupt_before=['tools']` in the agent to pause before each tool call. Ensure `checkpointer` is provided.
- [high] Detect Interrupt Chunks: In the streaming loop, check for `__interrupt__` in chunk data and confirm `state.next == ('tools',)` to identify a pause awaiting user approval.
- [high] Display Pending Tool Call: Retrieve the last tool call from the agent state and print its name and arguments to inform the user.
- [high] Handle User Confirmation: Prompt the user with `Разрешить? (Y/n):`. If approved, recursively call `ask_and_run(None, config)` to resume; otherwise, print 'Отменено' and break the loop.
- [high] Implement ask_and_run Function: Process streaming chunks for messages, updates, and interrupts, handling token output, tool calls, and pause logic as described.
- [high] Create Chat Loop: Continuously read user input, break on 'exit', and invoke `ask_and_run` with the appropriate message structure and config.
