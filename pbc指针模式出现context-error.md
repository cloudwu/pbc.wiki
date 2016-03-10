    local data = {account= "robot1"}
    local savebuffer, savelength
    local function _callback(buffer, length)
    	---在这里直接decode就没问题
    	savebuffer = buffer
    	savelength = length
    end
	-- message test
 	-- {
	--     required string account = 1;
	-- }
    protobuf.encode("test", data, _callback)
    protobuf.decode("test", savebuffer, savelength) ---这里出现context error