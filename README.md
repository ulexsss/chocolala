local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CollectionService = game:GetService("CollectionService")

local TARGET_TAG = "HitboxTarget"
local MAX_TRACK_DISTANCE = 120
local TICK_RATE = 0.05 -- 20 veces por segundo

local function getRootAndHumanoid(model: Model)
	local root = model:FindFirstChild("HumanoidRootPart") :: BasePart?
	local humanoid = model:FindFirstChildOfClass("Humanoid")
	if not root or not humanoid or humanoid.Health <= 0 then
		return nil, nil
	end
	return root, humanoid
end

local function hasLineOfSight(origin: Vector3, targetPos: Vector3, ignoreList: { Instance }): boolean
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = ignoreList

	local direction = targetPos - origin
	local result = workspace:Raycast(origin, direction, params)

	-- Si no choca con nada sólido antes del objetivo, hay línea de visión
	return result == nil
end

local function findClosestTrackedTarget(fromPosition: Vector3, ignoreModels: { Instance })
	local bestModel: Model? = nil
	local bestDistance = MAX_TRACK_DISTANCE

	for _, tagged in ipairs(CollectionService:GetTagged(TARGET_TAG)) do
		if tagged:IsA("Model") and not table.find(ignoreModels, tagged) then
			local root, humanoid = getRootAndHumanoid(tagged)
			if root and humanoid then
				local dist = (root.Position - fromPosition).Magnitude
				if dist <= bestDistance then
					local clearSight = hasLineOfSight(fromPosition, root.Position, { tagged, unpack(ignoreModels) })
					if clearSight then
						bestDistance = dist
						bestModel = tagged
					end
				end
			end
		end
	end

	return bestModel, bestDistance
end

local function getHitboxParts(model: Model): { BasePart }
	local parts = {}
	for _, desc in ipairs(model:GetDescendants()) do
		if desc:IsA("BasePart") then
			table.insert(parts, desc)
		end
	end
	return parts
end

-- Ejemplo de loop de trackeo para un origen (ej. un NPC, torreta o punto de mira)
local function trackFromOrigin(originPart: BasePart, ownerModel: Model)
	local elapsed = 0
	return RunService.Heartbeat:Connect(function(dt)
		elapsed += dt
		if elapsed < TICK_RATE then
			return
		end
		elapsed = 0

		if not originPart.Parent then
			return
		end

		local targetModel, distance = findClosestTrackedTarget(originPart.Position, { ownerModel })
		if targetModel then
			local targetRoot = targetModel:FindFirstChild("HumanoidRootPart") :: BasePart?
			if targetRoot then
				-- Acá podés orientar una torreta, proyectil o lógica de ataque hacia targetRoot.Position
				-- y consultar getHitboxParts(targetModel) para revisar partes específicas (Head, Torso, etc.)
				local hitboxParts = getHitboxParts(targetModel)
				print(string.format(
					"Trackeando a %s a %.1f studs (%d partes de hitbox)",
					targetModel.Name,
					distance,
					#hitboxParts
				))
			end
		end
	end)
end

-- Ejemplo de uso: crear una parte de prueba en Workspace llamada "TrackerOrigin"
local trackerPart = workspace:FindFirstChild("TrackerOrigin")
if trackerPart and trackerPart:IsA("BasePart") then
	trackFromOrigin(trackerPart, trackerPart)
end
