Chat Actions:
`        m_Socket.on("initialize", function(user, options)`
        `m_Socket.on("initialize_chat", function(options)`
        `m_Socket.on("initialize_messages", function(data) `
        `m_Socket.on("initialize_mod_messages", function(data)`
        `m_Socket.on("initialize_moderators", function(data)`
        `m_Socket.on("initialize_staff", function(data) `
        `m_Socket.on("user_list", function(users) `
        `m_Socket.on("too_busy", function() `
        `m_Socket.on("receive_message", function(data)`
        `m_Socket.on("receive_mod_message", function(data)`
        `m_Socket.on("receive_warning_message", function(data)`
        `m_Socket.on("user_joined", function(user)`
        `m_Socket.on("user_left", function(user) `
        `m_Socket.on("update_user_count", function(data) `
        `m_Socket.on("moderator_joined", function(user) `
        `m_Socket.on("moderator_left", function(user)`
        `m_Socket.on("staff_joined", function(user) `
        `m_Socket.on("staff_left", function(user) `
        `m_Socket.on("global_throttle_changed", function(data, moderator)`
        `m_Socket.on("mod_alert", function(alert)`
        `m_Socket.on("forceRefresh", function() `
        `m_Socket.on("full_reset", function()`
        `m_Socket.on("you_are_on", function(server)`
        `m_Socket.on("new_livestream", function() `
        `m_Socket.on("set_notification", function(notification)`
        `m_Socket.on("mod_action", function(action) {`
            `var message = "You got moderated!";`
            `switch (action.action) {`
                `case "user_throttle":`
                `case "ban":`
                `case "unban":`
            `}`
        `});`
        `m_Socket.on("message_deleted", function(data)`

Connection Actions:
	`m_Socket.on("connect", eventToState("connect"));`
	`m_Socket.on("reconnect_attempt", eventToState("reconnect_attempt"));`
	`m_Socket.on("reconnect", eventToState("reconnect"));`
	`m_Socket.on("reconnect_error", eventToState("reconnect_error"));`
	`m_Socket.on("reconnect_failed", eventToState("reconnect_failed"));`
	`m_Socket.on("connect_error", eventToState("error"));`
	`m_Socket.on("disconnect", eventToState("disconnect"));`
	`m_Socket.on("try_again", eventToState("try_again"));`
	`m_Socket.on("force_disconnect", eventToState("force_disconnect"));`
	`m_Socket.on("server_error", eventToState("server_error"));`
	`m_Socket.on("kick", eventToState("kick"));`
	`m_Socket.on("ping", function() {`
	`m_Socket.on("set_refresh_wait", function(wait) {`